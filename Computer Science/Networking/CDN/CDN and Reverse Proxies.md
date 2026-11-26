# CDN and Reverse Proxies

A CDN *is* a globally distributed reverse proxy with caching: every CDN behaves like the [[Proxies|reverse proxy]] in front of your app (TLS, routing, headers, WAF) — replicated to hundreds of PoPs with an edge cache bolted on.

**The Intuition:** A reverse proxy is one flagship shopfront hiding the workshop behind it. A CDN is that same shopfront franchised to every neighbourhood — same branding, same bouncer (WAF), same till (TLS), but each branch keeps its own shelves stocked (cache).

## Same job, different scale

| Concern | Single reverse proxy (Nginx) | CDN (Cloudflare, CloudFront, Fastly) |
|---|---|---|
| Position | in front of origin, one place | in front of origin, everywhere |
| TLS | terminates, one cert | terminates at edge, many PoPs |
| Routing/LB | `proxy_pass` to upstreams | anycast + health-checked origin pools |
| Headers | sets `X-Forwarded-For/Proto` | same, plus `CF-Connecting-IP`, `True-Client-IP` variants |
| WAF/rate-limit | ModSecurity, fail2ban | managed rulesets at edge (DDoS absorbed globally) |
| Caching | `proxy_cache`, one disk | tiered edge+shield cache, purge APIs |

- **Stacking is normal:** CDN at edge → Nginx/ingress at origin → app. Each layer terminates, re-adds `X-Forwarded-*`, and must be in the app's trusted-proxy list or IPs/protocols lie.
- **What the app sees changes:** every request arrives from CDN egress IPs with CDN-added headers — read the real client IP from `CF-Connecting-IP`/`X-Forwarded-For` (first entry), protocol from `X-Forwarded-Proto`, and enforce "CDN-only" at the firewall (see [[CDN Origin Servers]]).
- **Cloudflare-style overlap:** one vendor can be your DNS + CDN + WAF + LB + tunnel — convenient, and a single-vendor fate-share; keep origin portable.

```nginx
# Nginx behind a CDN: trust ONLY the CDN, take the leftmost untrusted IP
set_real_ip_from 103.21.244.0/22;   # CDN ranges (repeat per published list)
real_ip_header CF-Connecting-IP;     # or X-Forwarded-For
# app then sees the true client IP; direct-to-origin hits lack the header → drop
```

---

## Practice (try before peeking)

1. After adding a CDN, your rate limiter blocks the CDN's IP and nobody can log in. What broke?
2. Where should TLS terminate in CDN → Nginx → app, and what secures each hop?
3. When would you keep Nginx even with a full CDN in front?

<details><summary>Answers</summary>

1. The app reads TCP source IP (now always a CDN egress IP) instead of the forwarded client IP. Fix: trust `CF-Connecting-IP`/`X-Forwarded-For`, and rate-limit on that — from CDN ranges only, since clients can spoof the header directly.
2. Every hop terminates and re-originates: browser→edge (public cert at edge), edge→origin (origin cert, ideally mTLS or authenticated origin pull). Edge→origin over plain HTTP exposes traffic to the whole path — encrypt it.
3. Origin-side concerns the CDN can't see: private routing between services, request shaping with local knowledge (uploads, websockets pinning), serving non-HTTP internals, and a portable layer if you ever leave the CDN vendor.

</details>

---

**Common traps:**
- Trusting `X-Forwarded-For` from anyone — spoofable; accept it only from CDN/Nginx IPs, take the leftmost *added by your infrastructure*
- Double TLS + double compression — CDN decrypts/re-encrypts and may re-gzip already-gzipped bytes; terminate thoughtfully, compress once at the edge
- Assuming CDN WAF = done — it filters the web path only; APIs, origin-direct paths, and non-HTTP ports need their own rules
- No trusted-proxy config in the framework — generated links flip to `http://`, cookies lose `Secure`, redirects loop (see [[Proxies]] headers table)

---

**Takeaway:** CDN = reverse proxy at planetary scale — same headers, same trust rules, same origin discipline, just everywhere at once.


**Up:** [[CDN_Index]]
