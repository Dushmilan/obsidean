# Basic BGP Concepts

BGP (Border Gateway Protocol) is the path-vector protocol that glues autonomous systems together into the Internet: neighbours announce *which prefixes they can reach* plus policy, and each network independently picks its preferred way out — reachability with politics, not shortest-path.

**The Intuition:** BGP is airlines codesharing. No airline owns the whole globe or shares its internal ops; each announces "I can get you to these cities via my partners" and every airline picks its favourite itinerary by price and alliances — not by fewest miles.

## The four ideas that carry 90% of BGP

1. **Autonomous Systems (ASes).** The Internet is ~75k independently run networks (ISPs, campuses, clouds), each with an AS number. BGP is the *only* language they speak to each other — everything in [[Basic OSPF Concepts|OSPF]] stays inside one AS.
2. **Announcements, not maps.** A BGP update says "AS174 can reach `203.0.113.0/24` via AS174 AS3356…" — the AS-PATH grows with each hop. No shared map exists (nobody trusts outsiders with internals), so routers pick by **policy**: shortest AS-PATH, local preference, business relationship (customer > peer > provider).
3. **eBGP vs iBGP.** eBGP runs *between* ASes (learns the Internet); iBGP runs *inside* one AS (spreads what eBGP learned to all border routers). Your campus OSPF handles the interior; BGP handles the exits.
4. **Convergence is slow and leaky by design.** Policy beats speed: a withdrawn prefix can take minutes to settle globally, and a misconfigured announcement (leak/hijack) pulls traffic toward the liar because longest-match trusts the most specific claim — hence RPKI signing (see [[CIDR]] traps).

```text
Your AS ──eBGP── ISP-A ("I reach 0.0.0.0/0, cheap")
       └──eBGP── ISP-B ("I reach 0.0.0.0/0, pricey, but better to Asia")
→ table gets two defaults; policy prefers ISP-A generally, ISP-B for Asian prefixes.
```

## What BGP installs (and doesn't)

Chosen best-paths become ordinary [[Routing Tables|table]] rows — usually just defaults plus customer prefixes on small networks; only Tier routers hold the full ~1M-prefix table ([[CIDR]] aggregation is what keeps it that "small"). Packets then move exactly as in [[How Packets Move Across Networks]] — BGP only decided the *first* exit.

---

## Practice (try before peeking)

1. Why can't OSPF replace BGP between two ISPs?
2. ISP-A announces `203.0.113.0/24`; a stranger announces `203.0.113.128/25`. Where does traffic for `203.0.113.200` go, and what attack does this resemble?
3. Your dual-homed office prefers ISP-A but wants ISP-B as backup. Which mechanism expresses "prefer A" without deleting B?

<details><summary>Answers</summary>

1. OSPF needs one shared trusted map and one admin; ISPs share neither — they exchange only reachability claims plus policy across a trust boundary, which is BGP's job.
2. To the stranger — longest-prefix match prefers the `/25` over the `/24`. This is a prefix hijack (or accidental leak); RPKI/route filters exist to reject it.
3. Local-preference (or a higher-weighted default) toward ISP-A — B's routes stay in the table as fallback and take over if A's session drops.

</details>

---

**Common traps:**
- Thinking BGP picks the fastest path — it picks the most *preferred* by policy; latency never enters the decision
- Announcing what you shouldn't — leaking provider routes to another provider turns you into accidental transit and melts your links
- Expecting fast failover — BGP reconvergence is measured in minutes, not milliseconds; plan backups accordingly
- Confusing the default learned via BGP with your [[Default Gateway|gateway]] — the gateway is your LAN exit; BGP chose which ISP that exit prefers beyond your border

---

**Takeaway:** BGP is networks announcing reachability plus business policy — no shared map, preferred (not shortest) path wins, and it only picks the exit while hop-by-hop forwarding does the rest.


**Up:** [[Routing_Index]]
