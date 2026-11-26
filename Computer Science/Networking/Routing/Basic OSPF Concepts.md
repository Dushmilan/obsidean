# Basic OSPF Concepts

OSPF (Open Shortest Path First) is the link-state protocol routers use *inside* one organisation: every router learns the full local map, then each independently computes its own shortest paths with Dijkstra — fast reconvergence, no manual rows.

**The Intuition:** OSPF is everyone in town holding the same road map and agreeing on one rule — take the shortest route. When a bridge collapses, the town crier shouts once, everyone redraws, and nobody needs a traffic controller.

## The three ideas that carry 90% of OSPF

1. **Link-state, not rumour.** Each router floods "my links and their costs" to *all* routers in the area. Everyone builds the same map (the link-state database), then runs Dijkstra locally. Contrast distance-vector gossip ("my best distance is 3, trust me") — OSPF routers verify against the shared map instead.
2. **Cost = 1/thinking, roughly.** Cost defaults to reference-bandwidth ÷ link-bandwidth, so fast links look cheap and slow links expensive; admins override with explicit costs to steer traffic. Total path cost is the sum — lowest wins into the [[Routing Tables|table]].
3. **Areas bound the blast radius.** One flat flood domain works to a point; large networks split into areas with Area 0 (backbone) in the middle. A flap in one area reconverges locally instead of shaking the whole enterprise. (Exam trivia, rarely touched by hand: ABRs join areas, ASBRs inject externals.)

```text
R1 ──cost 10── R2
 │              │
cost 1       cost 1
 │              │
R3 ──cost 10── R4        R1→R4: direct? no link. Via R2 = 11, via R3 = 11 — tie → equal-cost load-balance
```

## What OSPF actually installs

Winning paths become ordinary [[Routing Tables|table]] rows — OSPF doesn't forward anything itself. It loses to a manually typed [[Static vs Dynamic Routing|static]] on equal prefixes (higher admin distance), and it only knows its own domain: reaching the Internet still needs a default (often injected into OSPF) plus [[Basic BGP Concepts|BGP]] at the border.

Neighbourship in one line: routers become **adjacent** over Hello packets, sync databases, then reflood only on change — quiet when stable, one flood + recompute per failure.

---

## Practice (try before peeking)

1. Why does every OSPF router converge on loop-free paths without anyone coordinating the computation?
2. A slow serial link keeps attracting traffic. What single knob fixes it, and why does that propagate correctly?
3. OSPF vs [[Basic BGP Concepts|BGP]] — which runs inside your campus, which talks to your ISP, and why not one protocol for both?

<details><summary>Answers</summary>

1. All routers compute from the *same* link-state database with the same Dijkstra rule, so each independently derives consistent shortest paths — loops resolve on the next recompute rather than needing a coordinator.
2. Raise that interface's cost. The new cost floods to every router, all Dijkstra runs penalise the link identically, and traffic shifts as one.
3. OSPF inside (fast convergence on a map you own, single admin), BGP at the edge (policy between organisations that refuse to share internals — no shared map possible). Scale and trust boundaries demand different tools.

</details>

---

**Common traps:**
- Treating cost as hop count — a 2-hop fast path routinely beats a 1-hop slow one
- Area 0 discontinuity — non-backbone areas must touch Area 0 (or a virtual link) or routes won't flow
- Redistributing without filters — injecting the whole Internet table into OSPF melts small routers
- Assuming OSPF crosses organisations — it doesn't; the ISP boundary is where OSPF ends and BGP begins

---

**Takeaway:** OSPF is one shared map plus Dijkstra on every router — flood the links, sum the costs, install the shortest, reflood on change.


**Up:** [[Routing_Index]]
