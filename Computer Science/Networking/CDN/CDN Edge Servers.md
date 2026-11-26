# Edge Servers

Edge servers are the CDN's Points of Presence (PoPs) — small caches placed in ISPs and cities near users that answer requests locally instead of forwarding everything to origin.

**The Intuition:** Edge servers are neighbourhood corner shops versus one central warehouse. Milk (your homepage logo) comes from around the corner in minutes; only exotic orders travel to the warehouse. Corner shops stock what locals actually buy (popular content), checked against the warehouse's catalogue (revalidation).

## How the edge fits

```text
user (Lagos) → edge PoP (Lagos, ~5ms) → HIT: answered locally
                                        MISS: edge → shield PoP → origin → cached on the way back
```

- **PoP anatomy:** thousands of servers per site — SSD cache tier, RAM hot tier, TLS terminators, request router. Anycast DNS steers you to the nearest healthy PoP automatically.
- **What's held:** hot objects in RAM (top 1% of URLs serve ~90% of hits), warm on SSD, everything else fetched once then kept per `Cache-Control` (see [[CDN Cache Control Headers]]).
- **Edge compute:** workers run your code *at* the PoP (A/B tests, auth checks, header rewrites, image resize) — logic without the origin round trip.
- Failure mode is graceful: dead PoP → DNS steers elsewhere; dead cache disk → refetch from shield/origin (slower, not broken).

---

## Practice (try before peeking)

1. A user in Lagos loads your US-hosted site in 200ms without a CDN, 20ms with one. What changed physically?
2. Your edge hit ratio is 99% for images but 12% for `/api/feed`. Is the CDN broken?
3. Why do CDNs anycast the same IP from every PoP instead of giving each PoP its own address?

<details><summary>Answers</summary>

1. Distance: the bytes now travel Lagos→Lagos (edge PoP) instead of Lagos→Virginia (origin) — ~5ms vs ~200ms of speed-of-light + router hops. Physics, not bandwidth, was the cost.
2. No — images are public, long-lived, and identical for everyone ([[Static vs Dynamic Content|static]]); feeds are personalised and short-lived (dynamic). Low hit ratio on dynamic content is expected; fix by caching the static shell at edge and fetching data client-side.
3. One anycast IP lets BGP route each user to the topologically nearest PoP with zero client logic, and a dead PoP disappears from routing — failover without DNS TTL waits.

</details>

---

**Common traps:**
- Assuming edge = compute parity — PoPs run isolates/WASM with CPU/memory/time limits, not your full app server; keep edge code tiny and stateless
- Measuring TTFB at origin and declaring the CDN useless — the win is at p95 on real user networks, not in your datacenter
- Ignoring PoP fill cost — the first MISS per PoP per object still hits origin; 300 PoPs × cold cache = 300 origin fetches (thundering herd on deploy — pre-warm or use a shield)
- Treating anycast as magic — misconfigured routing can send users to distant PoPs; monitor per-PoP latency, not global averages

---

**Takeaway:** Edge servers move copies of your content to the user — distance dies, origin breathes.


**Up:** [[CDN_Index]]
