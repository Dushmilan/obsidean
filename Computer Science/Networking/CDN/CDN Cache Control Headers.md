# CDN Cache Control Headers

`Cache-Control` directives (plus `Vary`, validators, and CDN-specific `Surrogate-Control`) are the origin's written orders to every cache layer — browsers obey `max-age`, CDNs obey `s-maxage`, and `private`/`no-store` decide who may keep a copy at all.

**The Intuition:** Cache headers are the storage label on each warehouse box: "shelf 1 year, shop display 1 minute" (`s-maxage` vs `max-age`), "staff only, never shelve" (`private`/`no-store`), "one box per language" (`Vary`). Every handler down the chain reads the label — the box's fate was decided at packing time (origin).

## The directive split that matters

```text
Cache-Control: public, max-age=60, s-maxage=3600, stale-while-revalidate=300
               │       │           │              └─ serve stale 5 min while refreshing in background
               │       │           └─ CDN edge: fresh 1 hour
               │       └─ browser: fresh 60 seconds
               └─ shared caches MAY store (private = browser-only, no-store = nobody)
Surrogate-Control: max-age=86400        ← CDN-only orders (stripped before browsers see it)
Surrogate-Key: product-9, category-x    ← purge tags (see CDN Cache Invalidation)
Vary: Accept-Encoding, Accept-Language  ← fold these request headers into the cache key
```

- **Precedence:** `s-maxage` (or `Surrogate-Control`) overrides `max-age` at the CDN only; `no-store` beats everything; explicit headers beat heuristic caching (never rely on "last-modified guessing" at edge).
- **Validators ride along:** `ETag`/`Last-Modified` let edges revalidate with `304`s instead of full refetches (see [[HTTP Caching]]) — cheap freshness for mid-TTL content.
- **`Set-Cookie` poisons cacheability:** most CDNs default to PASS on responses that set cookies — strip cookies off static paths or the edge never stores them.
- **`Vary` is a multiplier:** each listed header × each value = separate stored variant. `Vary: Accept-Encoding` (2–3 variants, fine) vs `Vary: Cookie` (one variant per user — cache destroyed).

```bash
# audit what your origin actually orders:
curl -sI https://example.com/app.js | grep -iE "^(cache-control|surrogate|vary|etag|set-cookie):"
```

---

## Practice (try before peeking)

1. `Cache-Control: max-age=3600` alone — browsers cache 1h, but the CDN also caches 1h. How do you get 1h at edge, 60s in browser?
2. Responses carry `Vary: Cookie` and hit ratio is ~0%. Why, and what's the fix?
3. A personalised greeting is embedded in otherwise static HTML marked `public, s-maxage=1h`. What leaks, and how do you restructure?

<details><summary>Answers</summary>

1. Add `s-maxage=3600` and drop browser TTL: `Cache-Control: public, max-age=60, s-maxage=3600`. The CDN reads `s-maxage`; browsers read `max-age`. (Or `Surrogate-Control` if you want browser orders untouched.)
2. Every distinct cookie value is a distinct cache key — each user MISSes forever. Fix: `Vary` only on headers that change the bytes (encoding, language), never on per-user state; serve personalised bits client-side or via edge includes.
3. User A's greeting gets cached at edge and served to user B — cross-user data leak. Restructure: cache the static shell (`public`), fetch the greeting client-side (`private`/`no-store` API), or assemble at edge per-user without storing.

</details>

---

**Common traps:**
- `no-cache` ≠ `no-store` — `no-cache` stores but revalidates (still hits edge); secrets need `no-store` (see [[HTTP Caching]])
- Heuristic caching surprises — no explicit directives + `Last-Modified` present = CDNs *guess* a TTL (often 10% of object age); always send explicit orders
- Forwarding `Authorization` to origin while caching the response as `public` — one user's data for all; `private` or `Vary: Authorization` (which still risks key explosion)
- Logging full headers with cookies/tokens to prove caching works — redact `Cookie`/`Authorization` before they hit disks (see [[HTTP Headers]])

---

**Takeaway:** Origin writes the label, every cache obeys it — split browser and edge TTLs deliberately, `Vary` narrowly, secrets never.


**Up:** [[CDN_Index]]
