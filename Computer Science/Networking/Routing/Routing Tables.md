# Routing Tables

A routing table is the lookup structure every IP-speaking device keeps: a list of destination prefixes mapped to a next hop or local interface, consulted for every packet that needs forwarding.

**The Intuition:** A routing table is a station departures board. You don't memorise every track in the country — you look up your destination, find the most specific line that covers it, and take the platform it names.

## Anatomy of one row

```text
Destination      Next hop / Interface   Meaning
10.1.2.0/24      eth2 (direct)          subnet plugged straight into eth2
10.0.0.0/8       via 10.0.0.2, eth1     send to neighbour 10.0.0.2
0.0.0.0/0        via 203.0.113.1, wan0  default: everything not matched above
```

Each row carries:

- **Destination prefix** — e.g. `10.1.2.0/24`, or a host route `/32` for one exact address (see [[CIDR]])
- **Next hop** — the neighbour to hand the packet to, or "directly connected" if the destination is on a local link
- **Interface** — which NIC to send it out of
- **Metric / administrative distance** — cost used to pick between two rows that match equally well; lower wins

## How the lookup works

1. Collect every row whose prefix covers the destination.
2. Pick the **longest prefix (most specific)** — `/32` beats `/24` beats `/8` beats `0.0.0.0/0`.
3. On an equal-length tie, pick the lowest metric / preferred source.
4. No match and no default → drop + ICMP "destination unreachable".

```text
Table: 0.0.0.0/0 via ISP, 10.0.0.0/8 via R1, 10.1.2.0/24 direct, 10.1.2.9/32 via R2

Packet for 10.1.2.9 → matches all four → /32 wins → via R2
Packet for 10.1.2.50 → matches three → /24 wins → direct on eth2
Packet for 8.8.8.8   → matches only /0 → via ISP
```

Inspect yours: `ip route` (Linux), `route print` (Windows), `show ip route` (Cisco). See [[Routing Decisions]] for the host-side check that happens before this table is even consulted.

## Where rows come from

- **Connected** — automatic when you assign an address to an interface.
- **Static** — typed by an admin; see [[Static vs Dynamic Routing]].
- **Dynamic** — learned from [[Basic OSPF Concepts|OSPF]] / [[Basic BGP Concepts|BGP]] gossip.
- **DHCP / SLAAC** — your [[Default Gateway|default gateway]] usually arrives this way.

---

## Practice (try before peeking)

1. Table holds `192.168.0.0/16 → R1` and `192.168.7.0/24 → R2`. Where does `192.168.7.20` go? Where does `192.168.9.9` go?
2. Two equal `/24` rows for the same destination exist with metrics 10 and 100. Which wins, and why doesn't longest-match decide this one?
3. A router has no `0.0.0.0/0` and receives a packet for an unknown destination. What happens?

<details><summary>Answers</summary>

1. `192.168.7.20` → R2 (`/24` is longer than `/16`). `192.168.9.9` → R1 (only the `/16` covers it).
2. Metric 10 wins — longest-match already tied (both `/24`), so the metric breaks the tie.
3. Drop + ICMP destination-unreachable (or silently drop, depending on config/firewall). No default means "no route for this".

</details>

---

**Common traps:**
- Reading the table top-to-bottom as if order matters — longest-match wins, not first-match
- A stale static row shadowing a fresh dynamic one (lower admin distance on statics by default on many boxes)
- Missing default route — LAN works, everything remote fails
- Forgetting the return path needs its own rows on the far side

---

**Takeaway:** A routing table is destination-prefix → next-hop rows, and every lookup is longest-match first, metric second.


**Up:** [[Routing_Index]]
