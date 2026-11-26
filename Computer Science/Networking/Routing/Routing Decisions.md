# Routing Decisions

Routing is the hop-by-hop choice of where to forward a packet: each router (and each sending host) consults a table, picks the most specific matching route, and hands the packet to the next hop — repeated until delivery.

**The Intuition:** Routing is a relay race where every runner only knows the next handoff. Nobody memorises the whole course; each runner reads the baton (destination address), checks their card (routing table), and passes it to whoever's next.

## Decision 1 (at the host): local or gateway?

The sending host ANDs the destination with its own [[Subnet Masks|mask]] (see [[IP Addressing]]):

```text
Me: 192.168.1.10/24        Dest: 192.168.1.77
AND → 192.168.1.0 == my net → LOCAL: resolve MAC via ARP, send directly.

Me: 192.168.1.10/24        Dest: 142.250.72.14
AND → 142.250.72.0 ≠ my net → REMOTE: send to default gateway (e.g. 192.168.1.1),
                               let routers handle it from here.
```

ARP (local) maps IP → MAC on the LAN; the gateway's MAC becomes the frame destination for everything remote. Getting this check wrong (bad mask, gateway off-subnet) is the classic "LAN works, Internet doesn't."

## Decision 2 (at each router): longest-prefix match

A routing table is destination → next-hop rows:

```text
Destination      Mask/GW              Interface   Meaning
0.0.0.0/0        via 203.0.113.1      wan0        default: everything else
10.0.0.0/8       via 10.0.0.2         eth1        corporate network
10.1.2.0/24      directly connected   eth2        local subnet
10.1.2.9/32      via 10.1.2.254       eth2        one special host
```

Packet for `10.1.2.9` matches three rows — the **longest (most specific) prefix wins**: `/32` beats `/24` beats `/8` beats the `/0` default. (Same rule as [[CIDR]] aggregation in reverse.) Metrics break ties between equal-length routes.

Inspect yours: `ip route` (Linux), `route print` (Windows).

## What's in the packet's journey

- **Per-hop rewrite**: each router decrements IPv4 **TTL** (hop limit in v6), rewrites L2 headers, and forwards. TTL hitting zero → packet discarded + ICMP "time exceeded" — which is exactly how `traceroute` maps each hop by sending probes with TTL = 1, 2, 3…
- **No end-to-end path is stored**: every hop re-decides independently, so forward and return paths may differ (asymmetric routing is normal).
- **NAT hops translate**: crossing a home router rewrites private → public source (see [[Public vs Private IPs]]); the routing decision itself is unchanged.
- **Return route required**: a reply needs a route *back*. "Request arrives but reply never returns" usually means the far side lacks a route to the source — check both directions.

## Static vs dynamic routes

| | Static | Dynamic (OSPF, BGP, …) |
|---|---|---|
| Who writes the table | Admin, by hand | Routers gossiping reachability |
| Fits | Home LAN, tiny nets, defaults | ISPs, enterprises, the Internet core |
| Failure mode | Stale after topology changes | Converges, but can flap or leak |

Your home router is nearly all static + one DHCP-learned default; the Internet core is BGP announcements between ~75k autonomous systems.

---

## Practice (try before peeking)

1. Host `A (10.0.0.5/24, gw 10.0.0.1)` pings `10.0.1.9`. Direct or via gateway? What does A ARP for?
2. A router holds `172.16.0.0/16 → R1` and `172.16.5.0/24 → R2`. Packet for `172.16.5.40` goes where? For `172.16.9.9`?
3. `traceroute` shows hops 1–4 then `* * *` to the target. List two distinct explanations.

<details><summary>Answers</summary>

1. Via gateway: `10.0.1.0` ≠ A's `10.0.0.0/24`. A ARPs for the **gateway's** MAC (`10.0.0.1`), puts the ping in a frame to the gateway, gateway routes onward. (A never ARPs for 10.0.1.9 directly.)
2. `172.16.5.40` → R2 (longest match: `/24` beats `/16`). `172.16.9.9` → R1 (only the `/16` covers it).
3. (a) A firewall past hop 4 drops ICMP/UDP probes (or deprioritises them) while forwarding real traffic fine — target reachable, just silent to traceroute. (b) Genuine routing blackhole past hop 4 — packets die there. Distinguish with `ping`/TCP to the target: if those work, it's (a).

</details>

---

**Common traps:**
- Wrong mask on the host — `/16` configured as `/24` (or reverse) silently flips local/remote decisions
- Missing return route — one-way ping success means the *forward* path works; check the way back
- Assuming symmetric paths — forward and reverse hops routinely differ; don't "verify" one direction from the other
- Blaming DNS for a routing fault — if the IP pings but the name fails, it's DNS; if the IP fails, it's routing (test IPs first, always)
- Forgetting NAT in the path — port-forward inbound, and remember replies must match a tracked session

---

**Takeaway:** Every hop asks one question — most-specific matching route for this destination? — and the chain of those answers *is* the path.


**Up:** [[Routing_Index]]
