# Content Negotiation

Content negotiation lets client and server agree on the best representation of a resource — format, language, encoding — via `Accept*` request headers, with the server's choice echoed in `Content-Type` / `Content-Language` / `Content-Encoding` (and `Vary` for caches).

**The Intuition:** Negotiation is ordering at a multilingual restaurant. You list preferences (English menu, no peanuts, small portion); the kitchen serves the closest match and labels what you got. The menu (resource) is one thing; the plate (representation) varies.

## The four axes

```text
Client asks:                        Server answers:
Accept: application/json            Content-Type: application/json
Accept-Language: fr, en;q=0.8       Content-Language: fr  (+ Vary: Accept-Language)
Accept-Encoding: gzip, br           Content-Encoding: br  (+ Vary: Accept-Encoding)
Accept-Charset / Accept-Datetime / Range … (niche: charsets, versioning, partial — 206)
```

- **`q`-values weight preferences:** `Accept: text/html, application/json;q=0.9` = HTML preferred, JSON acceptable. Server may still send `406 Not Acceptable` if nothing matches (or its default — most APIs just send JSON).
- **Encoding ≠ encryption:** `Content-Encoding: gzip` is compression the client must decode; `Transfer-Encoding: chunked` is framing the transport strips. Both must be undone in order.
- **Server-driven (headers) vs agent-driven (links):** APIs usually do server-driven via headers; the `Link: <…>; rel=alternate; hreflang=…` style lets the *client* pick (useful for language switchers, downloads).
- **Caching interaction:** every negotiated dimension must appear in `Vary`, or caches serve the wrong variant (see [[HTTP Caching]]) — at the cost of one cache entry per variant, so negotiate narrowly.

```bash
# negotiate explicitly:
curl -H "Accept: application/json" https://api.example.com/users/7
curl -H "Accept-Language: fr" -sI https://example.com/ | grep -iE "content-language|vary"
```

---

## Practice (try before peeking)

1. An API ignores `Accept: application/xml` and returns JSON with `Content-Type: application/json`. Acceptable? When must it return `406` instead?
2. Responses vary by `Accept-Encoding` but carry no `Vary` header. A gzip-capable client caches, then a plain client requests. What breaks?
3. `Content-Type: application/json` + `Content-Encoding: gzip` arrive together. What does the client undo, in what order?

<details><summary>Answers</summary>

1. Acceptable in practice — servers may substitute their default when the preference can't be met (document it). Strict `406` is for servers that guarantee negotiation (e.g. versioned media types like `application/vnd.api+json; version=2` where guessing wrong is dangerous).
2. Cache poisoning by encoding: the cache keys on URL only and replays gzip bytes to a client that can't decode them (garbage download). `Vary: Accept-Encoding` splits the key per encoding.
3. Transport framing first (`Transfer-Encoding` if present), then `Content-Encoding` (gunzip), then parse per `Content-Type` (JSON). Each layer describes the bytes the layer below produced.

</details>

---

**Common traps:**
- Versioning purely by `Accept` media type without a URL fallback — undebuggable in browsers, invisible in logs; pair with explicit versions
- `Vary: *` on hot resources — disables nearly all shared caching; list exact headers instead
- Trusting `Accept` for security decisions — it's a preference hint, spoofable; authorise on credentials, not format asks
- Double-compressing (gzip at origin + gzip at CDN) — negotiate once, compress once, at the edge nearest the client

---

**Takeaway:** One resource, many representations — the client ranks, the server decides, `Vary` keeps caches honest.


**Up:** [[HTTP_Index]]
