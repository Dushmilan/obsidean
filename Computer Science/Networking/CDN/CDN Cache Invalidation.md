# CDN Cache Invalidation

Cache invalidation removes or refreshes stale CDN copies before their TTL expires — via versioned URLs (best), API purges (targeted), or short TTLs + revalidation (simplest), because an edge serving exactly what it was told is never the villain.

**The Intuition:** Invalidation is recalling newspapers with yesterday's headline. Best: print each edition with a new date so old copies are obviously old (versioned URLs). Otherwise: phone every newsstand to bin them (purge). Worst: wait for readers to complain (long TTL + hope).

## The three strategies, ranked

```text
1. VERSION (don't invalidate — never reuse a URL):
   app.a3f9c1.js + Cache-Control: immutable, max-age=1y   ← deploy = new URL, old copies harmless
2. PURGE (tell the CDN to forget):
   POST /zones/:id/purge_cache {files: ["/prices.json"]}  ← seconds–minutes, per-URL / tag / prefix
3. SHORT TTL + REVALIDATE (let expiry do it):
   s-maxage=60 + stale-while-revalidate=300               ← at most 60s stale, background refresh
```

- **Purge flavours:** single URL (surgical), tag/surrogate-key (all product images at once — tag at origin with `Surrogate-Key: product-9`), prefix/wildcard (whole `/blog/*`), full purge (nuclear — cold-cache thundering herd, avoid).
- **Soft purge:** mark stale but keep serving while revalidating — no MISS latency spike, brief staleness instead of brief slowness.
- **Propagation isn't instant:** purges promise seconds-to-minutes across 300 PoPs; design for the window (read-after-write flows must bypass cache, not purge-and-pray).

```bash
# Cloudflare: purge one URL (surgical, keeps everything else warm)
curl -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE/purge_cache" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  --data '{"files":["https://example.com/prices.json"]}'
```

---

## Practice (try before peeking)

1. Deploys rename `app.<hash>.js` but keep `/index.html` at `s-maxage=60`. Why does this pairing work?
2. You purge `/prices.json` then immediately GET it and get the old price. Two benign explanations?
3. Why is "purge everything on every deploy" an anti-pattern at scale?

<details><summary>Answers</summary>

1. Immutable hashed assets never need invalidation (new URL = new key); the tiny HTML shell revalidates within 60s and points at the new hashes. Long-cache the heavy bytes, short-cache the pointer.
2. (a) Purge still propagating — some PoPs evict in seconds, stragglers take minutes. (b) Browser cache: the CDN purged, but *your* tab served `disk cache` — hard-refresh or check `age`/`cf-cache-status` to see the edge verdict.
3. Full purge cold-starts every PoP at once — the next minute sends 100% of traffic to origin (the thundering herd you built a CDN to avoid). Purge by URL/tag, or better, version filenames so purges are unnecessary.

</details>

---

**Common traps:**
- Purging the CDN but forgetting the browser (`max-age` still long) — users keep the old bytes; version or shorten browser TTL too
- Surrogate-keys never emitted at origin — purge-by-tag silently purges nothing; emit keys with every cacheable response
- Treating purge as synchronous — post-purge reads can still HIT stale on slow PoPs; confirmation APIs poll per-PoP, not global
- `Vary` explosion + purge confusion — purging one URL purges *all its variants*; with 20 language variants that's 20 refetches, not 1 (see [[CDN Cache Control Headers]])

---

**Takeaway:** Version what you can, purge what you must, expire the rest — invalidation is a design choice, not an emergency button.


**Up:** [[CDN_Index]]
