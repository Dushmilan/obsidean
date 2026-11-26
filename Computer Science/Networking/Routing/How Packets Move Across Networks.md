# How Packets Move Across Networks

A packet crosses networks hop by hop: the sending host decides local vs [[Default Gateway|gateway]], then each router does a [[Routing Tables|table]] lookup, decrements TTL, rewrites the L2 frame, and forwards — until some router finds the destination on a directly connected link.

**The Intuition:** Forwarding is a bucket brigade across villages. Nobody knows the full route to the far city; each person reads the label, checks their own signpost, and hands the bucket to the next village — the label (IP) never changes, only the hands (MACs) carrying it do.

## The journey, end to end

```text
PC ──LAN── R1 ──ISP── R2 ──ISP── R3 ──LAN── Server (142.250.72.14)
 1. PC: 142.250.72.14 not in 192.168.1.0/24 → frame to gateway R1
 2. R1: longest-match → ISP next hop; TTL 64→63, new L2 frame
 3. R2: longest-match → next ISP hop; TTL 63→62, new L2 frame
 4. R3: destination on connected LAN → ARP + deliver direct
```

Three things happen at **every** router hop:

- **L3 lookup** — longest-prefix match in the [[Routing Tables|table]] picks the next hop.
- **TTL decrement** (hop limit in [[IPv6]]) — hits zero → discard + ICMP time-exceeded, which is exactly how `traceroute` maps each hop with probes of TTL 1, 2, 3…
- **L2 rewrite** — source/dest MACs replaced for the next link; the IP header (minus TTL) is untouched.

## What the path does *not* guarantee

- **No stored path** — each hop re-decides independently, so forward and return routes routinely differ (asymmetry is normal).
- **Return route required** — the reply needs its own chain of rows back; "request arrives, reply never returns" means the far side lacks a route to the source.
- **Middleboxes translate, not route** — home NAT swaps private → [[Public vs Private IPs|public]] source, firewalls may drop probes while forwarding real traffic (a `* * *` in traceroute is often just filtered probes, not a dead path).

## Reading the symptoms

| Symptom | Likely layer |
|---|---|
| LAN pings work, outside IPs fail | Missing [[Default Gateway|gateway]] or router's default |
| Outside IP works, names fail | DNS, not routing — test IPs first, always |
| One direction works | Missing return route or NAT/firewall state |
| `traceroute` dies mid-path but TCP works | Probes filtered past that hop, path itself fine |

Deeper mechanics of each decision live in [[Routing Decisions]]; how tables get their rows lives in [[Static vs Dynamic Routing]].

---

## Practice (try before peeking)

1. PC `192.168.1.10/24` sends to `142.250.72.14`. State the dest MAC on the LAN leg and whether the dest IP changes at any hop.
2. `traceroute` shows hops 1–4 then `* * *` to the end, but `curl` to the target works. Two explanations — which is likelier?
3. A request reaches the server but the reply never arrives. Name the two most likely causes.

<details><summary>Answers</summary>

1. Dest MAC = the gateway's MAC (learned via ARP); dest IP stays `142.250.72.14` all the way — only L2 headers and TTL change per hop.
2. (a) A firewall past hop 4 drops/deprioritises traceroute probes while forwarding TCP fine. (b) Genuine blackhole past hop 4. Since `curl` works, (a) — the path is alive, only the probes are filtered.
3. No return route on the far side (or its gateway), or NAT/firewall state dropping the reply — check the reverse table and NAT session table, not just the forward path.

</details>

---

**Common traps:**
- Assuming symmetric paths — never "verify" the reverse direction from the forward hops
- Reading `* * *` as failure — filtered probes look identical to dead links; confirm with real traffic
- Blaming DNS for routing faults (or reverse) — IP-first testing separates them in seconds
- Forgetting TTL exists — routing loops kill packets via TTL expiry instead of looping forever, which is the point

---

**Takeaway:** Crossing networks is lookup → decrement TTL → rewrite L2 → forward, repeated per hop — the destination IP never changes, only its carriers do.


**Up:** [[Routing_Index]]
