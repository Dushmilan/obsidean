# CDN Request Flow

A CDN request flows DNS → nearest edge → (HIT: serve) or shield → origin → cached copy streams back down the tiers — each layer adding headers, each verdict visible in `age` and cache-status headers.

**The Intuition:** Ordering a book: phone the corner shop (edge) — on the shelf? Delivered in minutes (HIT). Not there? The shop phones the regional depot (shield) — stocked? Couriered over (shield HIT). Nobody has it? The press prints one (origin), and every shelf stocks a copy for the next buyer (MISS fill).

## The full walk (MISS and HIT)

```text
1. DNS:      user resolves example.com → anycast IP of nearest healthy PoP (BGP decides)
2. EDGE:     TLS terminates at PoP → check cache key (URL + Vary)
   ├─ HIT:   serve from RAM/SSD + headers: cf-cache-status: HIT, age: 48213 → DONE (~5-20ms)
   └─ MISS:  forward to shield PoP (one per region)
3. SHIELD:   HIT? serve to edge (edge stores too) : forward to origin
4. ORIGIN:   app builds 200 + Cache-Control → shield stores → edge stores → user
             each layer strips CDN-only headers (Surrogate-Control) before passing down
5. DYNAMIC:  POST / private / pass-listed → skips all caches, routed via smart backbone (DSA)
```

- **Request mutation down the chain:** edge adds `X-Forwarded-For`, geo/country headers, normalises query (drops `utm_*` if configured); origin must trust only CDN ranges (see [[CDN and Reverse Proxies]]).
- **Collapse + waiting:** 10 simultaneous MISSes for one URL collapse into 1 upstream fetch (request coalescing); the other 9 wait — thundering-herd-proof by default.
- **Failure behaviour:** edge-down → anycast reroutes; shield-down → edge fetches origin direct; origin-down → serve `stale-if-error` / `stale-while-revalidate` while alarming (see [[CDN Caching]]).
- **Trace it live:** `curl -sI` twice — first `MISS` + `age: 0`, second `HIT` + climbing `age`.

```bash
# watch a MISS become a HIT:
curl -sI https://example.com/prices.json | grep -iE "^(cf-cache-status|x-cache|age):"
# MISS, age: 0  →  (repeat)  HIT, age: 12  →  (repeat)  HIT, age: 48
```

---

## Practice (try before peeking)

1. Ten users request a cold URL simultaneously. How many origin fetches, and why?
2. `age: 48213` with `cf-cache-status: HIT` — what do the two headers jointly prove?
3. Origin is down for 2 minutes. Users notice nothing. Which mechanism covered it, and what had to be configured in advance?

<details><summary>Answers</summary>

1. One — request coalescing (origin shielding collapses concurrent MISSes for the same key into a single upstream fetch; the rest wait for the shared copy).
2. The copy was stored ~13.4h ago (`age`) and this response came from edge cache (`HIT`) — no tier was contacted. (If `age` exceeds the advertised `s-maxage`, something is serving stale — check `stale-*` directives.)
3. Stale serving (`stale-while-revalidate` / `stale-if-error`): edges kept answering from expired copies while origin recovered. Required in advance: those directives on cacheable responses (see [[CDN Cache Control Headers]]) — unconfigured edges would have MISSed straight into the outage.

</details>

---

**Common traps:**
- Reading `200 (disk cache)` in DevTools as a CDN HIT — that's the *browser*; the edge verdict needs `age`/`cf-cache-status` from a network fetch
- Assuming MISS = broken — MISSes install the copies HITs serve; a healthy CDN shows MISSes on deploy/purge and HITs after
- Forgetting query normalisation — `?utm_source=x` variants MISS separately per click; strip marketing params at edge or the flow multiplies
- No dead-origin plan — without stale directives + shield, one origin blip converts to a global MISS-storm (see [[CDN Origin Servers]])

---

**Takeaway:** DNS picks the shop, tiers pick the shelf — HITs flow down, MISSes fill up, headers narrate every step.


**Up:** [[CDN_Index]]
