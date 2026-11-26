# Static vs Dynamic Content

Static content is identical for everyone and cacheable for ages (images, JS, CSS, fonts); dynamic content is built per user or per moment (feeds, carts, dashboards) — the CDN caches the first aggressively and accelerates the second without storing it.

**The Intuition:** Static is a printed poster — print once, pin up everywhere for a year. Dynamic is a whiteboard with today's specials — re-chalked constantly; the most you can do is keep the frame (layout) ready and send a fast courier for the words (API data).

## Telling them apart (and treating each right)

| | Static | Dynamic |
|---|---|---|
| Examples | `logo.png`, `app.<hash>.js`, fonts, videos | `/api/feed`, cart, search results, account pages |
| Cache TTL | immutable, months–year | seconds, `private`, or `no-store` |
| Key | URL only | URL + user/session (often uncacheable) |
| CDN move | cache at edge, serve forever | DSA: smart routing, TCP/TLS optimisation, no store |

- **The hybrid that wins:** cache the static *shell* (HTML skeleton, JS, CSS) at edge for everyone; fetch dynamic *data* client-side per user. Personalisation lives in JSON, not in HTML.
- **Dynamic Site Acceleration (no-store, still faster):** Argo-style smart routing (least-congested backbone), edge TLS termination, [[Keep Alive and Persistent Connections|keep-alive]] + [[Connection Multiplexing|multiplexed]] origin links, compression — 20–50% latency cuts with zero caching.
- **Edge assembly:** ESI/edge workers stitch cached fragments + one dynamic hole per user — full-page cache HITs with a personalised slot, no client waterfall.
- **Streaming split:** static-ify the manifest/segments (HLS `.m3u8` short TTL, `.ts` long TTL) — video is "static chunks + dynamic playlist".

```text
GOOD:  /shell.html (edge, public, 60s) + /api/me (private, no-store) + /app.<hash>.js (immutable, 1y)
BAD:   /dashboard.html with username baked in, marked public  ← cached greeting leaks across users
```

---

## Practice (try before peeking)

1. `/api/feed` has a 2% edge hit ratio. Teammate calls the CDN useless — agree?
2. A dashboard embeds the username in server-rendered HTML cached as `public`. What's the failure, and give two restructures?
3. Live video can't be "cached for a year" — how do CDNs still help?

<details><summary>Answers</summary>

1. No — 2% on personalised dynamic is *normal*; the CDN still accelerates via edge TLS, smart routing, and origin keep-alive (DSA). Judge dynamic by TTFB improvement, not hit ratio; judge the static shell by hit ratio.
2. Cross-user leak: user A's name served to user B from edge. Restructure: (a) static shell cached + client-side `/api/me` fetch; (b) edge-worker assembly with the greeting slot marked `private` while the shell stays `public`.
3. Segment caching: `.ts` chunks are immutable and cached long at edge (every viewer of the same second shares them); only the tiny live manifest revalidates every few seconds. Plus edge TLS + capacity absorbing the viewer spike origin never could.

</details>

---

**Common traps:**
- Baking per-user bytes into `public` HTML — the leak that greets strangers by your name; personalise client-side or at edge
- Query-string personalisation (`/feed?user=7` cached public) — one user's JSON served to all; scope dynamic to `private`/`no-store` + auth
- Writing off DSA ("not cached = not helped") — routing, connection reuse, and TLS-at-edge still cut dynamic latency substantially
- Static filenames without hashes + long TTL — undeployable; fingerprint everything immutable (see [[CDN Cache Invalidation]])

---

**Takeaway:** Cache the poster, accelerate the whiteboard — static by URL, dynamic by route, personalised never shared.


**Up:** [[CDN_Index]]
