# Origin Servers

The origin server is the authoritative source — your actual application that builds responses, owns the database, and answers whenever no cache (edge, shield, or browser) can.

**The Intuition:** The origin is the printing press; edge servers are bookshops with shelves. Readers buy from shelves (fast); only when a title is missing does the shop phone the press to print and ship a copy — which the shop then shelves for the next reader.

## Origin's job in a CDN world

```text
browser → edge (HIT? serve) → shield (HIT? serve) → origin (build fresh, 200 + Cache-Control)
```

- **Authoritative, not fast:** origin decides correctness (auth, DB reads, personalisation); the CDN decides *delivery*. Design origins for truth, edges for speed.
- **Only cacheable misses should arrive:** with a tuned CDN, origin sees ~1–10% of requests (unique/personalised/expired). If origin sees 100%, the CDN is decoration — check `Cache-Control` and `Vary` (see [[CDN Cache Control Headers]]).
- **Shielding:** a mid-tier PoP (shield) sits between edges and origin so 300 edges MISSing the same object produce 1 origin fetch, not 300 (see [[CDN Request Flow]]).
- **Hardening:** origin accepts traffic *only* from the CDN (security-group allowlist, mutual TLS, secret header) — direct-to-origin bypasses WAF, rate limits, and caching.

```bash
# prove origin is shielded: only CDN ranges should reach it
# AWS Security Group / firewall: allow Cloudflare/CloudFront published IP ranges on 443, deny 0.0.0.0/0
curl -sI https://origin-internal.example.com/   # should fail from your laptop
curl -sI https://example.com/ | grep -iE "^(cf-cache-status|x-cache):"
```

---

## Practice (try before peeking)

1. After putting a CDN in front, origin CPU didn't drop. Name two configuration causes.
2. Why must the origin be unreachable directly from the Internet?
3. A deploy changes one API field and edge keeps serving the old JSON for an hour. Whose "fault" — edge or origin?

<details><summary>Answers</summary>

1. (a) Responses marked `private`/`no-store` (or cookies on every response) make nothing cacheable — see [[CDN Caching]]. (b) Cache key includes a per-user header/cookie, so every user is a unique MISS. Both send 100% of traffic through.
2. Direct access bypasses every CDN protection (WAF, DDoS absorption, rate limiting) and every cache — attackers get a slow, unprotected path straight to your database-backed app. Lock origin to CDN egress IPs + mTLS.
3. Origin's headers, edge's obedience: the old response carried a long `max-age`/`s-maxage`, so serving it is *correct* caching. Fix at origin (versioned URL or shorter TTL) or purge (see [[CDN Cache Invalidation]]) — not by blaming the edge.

</details>

---

**Common traps:**
- Leaving origin publicly diallable "for debugging" — it becomes the attack path and the cache-bypass path; debug via CDN bypass headers/tokens instead
- Building responses at origin that can never cache (timestamps, CSRF tokens, user names embedded in "static" HTML) — split static shells from dynamic fragments
- No stale-origin fallback — if origin dies during an outage, edges with `stale-while-revalidate`/`stale-if-error` could keep serving; without it, one origin blip is a global outage
- Scaling origin for peak instead of caching for peak — cache absorbs 10× spikes for free; origin autoscale is the expensive backup

---

**Takeaway:** Origin is the source of truth, not the servant of traffic — cacheable by default, reachable only via the CDN.


**Up:** [[CDN_Index]]
