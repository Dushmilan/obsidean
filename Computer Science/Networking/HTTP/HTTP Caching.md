# HTTP Caching

HTTP caching stores reusable responses (client, proxy, CDN) and replays them without contacting origin, governed by response directives (`Cache-Control`, validators) — the difference between a repeat visit costing zero round trips and full price.

**The Intuition:** Caching is a pantry. Fresh groceries (responses) carry a use-by date (`max-age`); expired ones get sniff-tested with the shop (revalidation: "still good?") before being thrown out. Staples (logos, fonts) get a year's supply; milk (API JSON) gets minutes.

## The two mechanisms

```text
FRESHNESS (serve without asking):
  Cache-Control: public, max-age=31536000, immutable   ← logo.png: 1 year, never revalidate
  Cache-Control: private, max-age=60                   ← per-user API JSON: 60s, browser only

VALIDATION (ask cheaply — 304 means "still fresh"):
  Server: ETag: "v3"  +  Last-Modified: Tue, 09 Sep 2026 ...
  Client: If-None-Match: "v3"  /  If-Modified-Since: ...
  Server: 304 Not Modified (no body)  — or 200 + new body + new ETag
```

- **Freshness hierarchy:** `Cache-Control` beats `Expires`; `no-store` = never keep (secrets), `no-cache` = misleadingly named "store but revalidate every time".
- **Validators:** `ETag` (content hash/version — strong) beats `Last-Modified` (1-second-granularity timestamp — weak); `If-None-Match` wins ties.
- **Cache key:** method + URL (+ `Vary` headers — see [[Content Negotiation]]); POSTs aren't cached by default, GETs are.
- **Where:** browser (private), shared proxy/CDN (public, `s-maxage`/`Surrogate-Control` split), each layer re-checking directives.

## Invalidation that actually works

```text
NEVER:  logo.png with max-age=1y, then overwrite the file   (clients keep the old bytes for a year)
ALWAYS: logo.a3f9c1.png (content hash in the name) + immutable
API:    short max-age + ETag revalidation → 304s are cheap, stale windows are bounded
PURGE:  CDN API to nuke a URL on deploy (eventual, not instant — design for it)
```

---

## Practice (try before peeking)

1. Users still see yesterday's logo a week after deploy. The file kept its name with `max-age=31536000`. What went wrong and what's the fix?
2. An API response carries `Cache-Control: private, max-age=60` + `ETag: "v3"`. Describe the two requests at t=30s and t=90s.
3. Why must a response that varies by `Accept-Language` include `Vary: Accept-Language`?

<details><summary>Answers</summary>

1. Long freshness on a mutable URL — caches are *correct* to keep it. Fix: fingerprint the filename (`logo.<hash>.png`) so each deploy is a new cache key, keeping `immutable` safely.
2. t=30s: fresh — served from cache, zero network. t=90s: stale — client revalidates with `If-None-Match: "v3"`; unchanged → `304` (no body), changed → `200` + new body and ETag.
3. Otherwise a cache keys only on URL and may serve the English bytes to a French requester. `Vary` folds the negotiated header into the cache key — at the cost of one cache entry per variant (see [[Content Negotiation]]).

</details>

---

**Common traps:**
- `no-cache` meaning "don't store" — it means "store but revalidate"; `no-store` is the don't-store one
- Caching authenticated/personalised responses as `public` — one user's data served to all; default personalised to `private`/`no-store`
- Ignoring `Vary` on negotiated responses — cache poisoning by language/encoding variant
- Query-string cache-busting (`app.js?v=2`) through CDNs that ignore query strings — fingerprint the path instead

---

**Takeaway:** Cache by freshness, confirm by validation, invalidate by renaming — never by hoping.


**Up:** [[HTTP_Index]]
