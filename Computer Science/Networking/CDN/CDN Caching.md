# CDN Caching

CDN caching stores origin responses at edge and shield PoPs and replays them for later requests — governed by origin headers, cached per URL (+`Vary`), and reported as HIT / MISS / PASS / STALE on every response.

**The Intuition:** CDN caching is a photocopier at the corner shop. First customer orders a rare form (MISS — the shop faxes the warehouse, copies it, files the copy). Next hundred customers get the filed copy in seconds (HIT). Some documents are marked "never copy" (PASS — always fetch fresh).

## HIT, MISS, PASS, STALE

```text
HIT:   edge has fresh copy → served in ~ms (cf-cache-status: HIT / x-cache: Hit from cloudfront)
MISS:  edge lacks it → fetched from shield/origin, stored, then served (next request: HIT)
PASS:  deliberately uncacheable (private, Set-Cookie, POST) → always forwarded, never stored
STALE: expired copy served anyway (revalidating in background or origin down — stale-while-revalidate / stale-if-error)
```

- **Cache key:** URL + query (if configured) + `Vary` headers — one differing `Accept-Language` can mean 20 stored variants (see [[CDN Cache Control Headers]]).
- **Tiering:** edge MISS → shield PoP (regional aggregator) → [[CDN Origin Servers|origin]]. Shield turns 300 edge refetches into 1 origin hit.
- **TTL split:** browsers obey `max-age`, CDNs obey `s-maxage` (or `Surrogate-Control`) — cache 1 year at edge, 1 minute in browser is a legal, useful split.
- Hit ratio is *the* metric: >95% static, lower dynamic is normal (see [[Static vs Dynamic Content]]). Watch it per content-type, not globally.

```bash
# read the verdict on any response:
curl -sI https://example.com/logo.png | grep -iE "^(cf-cache-status|x-cache|age|cache-control):"
# age: 48213  → seconds since edge stored it (proves HIT served an old copy)
```

---

## Practice (try before peeking)

1. First request for a new image takes 800ms (`MISS`), the next takes 15ms (`HIT`). Explain both numbers.
2. Every response shows `PASS` though the content is public and static. Name two likely header causes.
3. Why does a shield PoP exist — why don't all edges fetch straight from origin?

<details><summary>Answers</summary>

1. MISS paid the full path (edge→shield→origin→back, plus TLS/DB at origin); HIT was served from edge RAM/SSD ~5ms away. The MISS also *installed* the copy the HIT used.
2. (a) `Cache-Control: private`/`no-store` (or `Set-Cookie` on the response — most CDNs refuse to cache it). (b) Request carries a cookie/authorisation the CDN is configured to always forward uncacheably. Fix headers or strip cookies for static paths.
3. Fan-in: 300 edges MISSing one deploy would hammer origin 300× (thundering herd). The shield collapses them into one origin fetch and fans the copy back out.

</details>

---

**Common traps:**
- Caching with cookies in the key "to be safe" — every user becomes a unique MISS; strip cookies off static paths instead
- Ignoring query strings either way — `?v=2` ignored means stale JS forever; `?utm_*` included means one object per ad click (normalise: ignore marketing params)
- Treating hit ratio as one number — 99% images + 5% API averages to a lie; track per route/content-type
- Confusing browser caching with edge caching — a `200 (disk cache)` in DevTools never touched the network; check `age`/`cf-cache-status` to see the *edge* verdict (see [[HTTP Caching]] for the browser half)

---

**Takeaway:** HITs are served, MISSes are invested, PASSes are chosen — every response carries its verdict in the headers.


**Up:** [[CDN_Index]]
