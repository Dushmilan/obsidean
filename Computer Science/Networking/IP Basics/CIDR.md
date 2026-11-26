# CIDR

CIDR (Classless Inter-Domain Routing) is the system that replaced address classes: any network is written as `address/prefix-length` (e.g. `192.168.1.0/24`), with the prefix free to fall on any bit boundary.

**The Intuition:** Classes sold land in fixed plot sizes (mansion / house / flat). CIDR is a surveyor who draws whatever size plot you actually need — and lets estate agents advertise whole streets as one listing (aggregation).

## The notation

```text
192.168.1.0/24
└─ base address ┘ └ prefix: first 24 bits are "network"
```

Rules that keep it valid:
- The prefix `/n` means n leading 1-bits in the [[Subnet Masks|mask]] (`/24` = `255.255.255.0`).
- The base address should have all host bits zero (`192.168.1.0/24`, not `192.168.1.7/24` — `.7` has host bits set).
- Works identically for [[IPv6]]: `2001:db8::/32` is a /32 of v6 space.

## What "classless" fixed

| Classful (pre-1993) | CIDR |
|---|---|
| Only /8, /16, /24 allocations | Any /n — right-sized blocks |
| Need 300 hosts → waste a 65k Class B | Get a /23 (512), waste ~200 |
| Every network a separate route | Adjacent blocks merge into one route |

**VLSM** (Variable Length Subnet Masks) is the same idea applied *inside* one organisation: carve a `/24` into a `/26` for staff, a `/28` for printers, a `/30` for each router-to-router link — no uniform size required.

## Aggregation (supernetting): fewer routes, faster routers

Four contiguous `/24`s share their first 22 bits, so an ISP advertises one prefix instead of four:

```text
192.168.0.0/24  ┐
192.168.1.0/24  │  all start 11000000.10101000.000000xx
192.168.2.0/24  │  → one announcement: 192.168.0.0/22
192.168.3.0/24  ┘
```

This is why the global routing table (~1M routes) isn't tens of millions: edge networks aggregate before announcing upstream. Aggregation only works because CIDR lets prefixes end anywhere — classful boundaries couldn't merge like this.

## Where CIDR meets forwarding

A router holding both `10.0.0.0/8` and `10.1.2.0/24` sends a packet for `10.1.2.9` via the `/24` — **longest-prefix match**: the most specific covering route wins. Full mechanics in [[Routing Decisions]].

---

## Practice (try before peeking)

1. Aggregate `172.16.4.0/24` + `172.16.5.0/24` + `172.16.6.0/24` + `172.16.7.0/24` into one prefix.
2. Why is `10.0.5.9/24` a sloppy (if understandable) way to write a network?
3. A router knows `0.0.0.0/0` via ISP-A and `203.0.113.0/24` via ISP-B. Where does a packet for `203.0.113.44` go?

<details><summary>Answers</summary>

1. Third octet runs `000001xx` in binary (4–7 share the top 6 bits) → `172.16.4.0/22` (covers .4–.7, 1022 hosts).
2. Host bits are set (`.5.9` ≠ zero in the last octet). The network is `10.0.5.0/24`; `10.0.5.9/24` describes a *host on* that network. Writing it as the network invites off-by-subnet errors.
3. ISP-B — longest-prefix match: `/24` is more specific than the `/0` default, so the specific route wins even though both cover the destination.

</details>

---

**Common traps:**
- Prefixes that don't fall on octet lines (`/22`, `/27`) — do the binary, don't eyeball the decimals
- Announcing unaggregated prefixes upstream — bloats the global table; aggregate at boundaries
- Confusing the *host route* `/32` (exactly one address) with "no mask"
- Deaggregation attacks / route leaks — someone announces your more-specifics; longest-match then hijacks your traffic (hence RPKI)

---

**Takeaway:** CIDR is `address/n` on any bit boundary — right-sized allocations inside, aggregated announcements outside.


**Up:** [[IP Basics_Index]]
