# HTTP Status Codes

Status codes are the machine-readable verdict of a response — a 3-digit number in families (1xx–5xx) telling the client what happened and what to do next, independent of whatever the body says.

**The Intuition:** Status codes are referee signals. The crowd (body) may cheer or argue, but the whistle + hand gesture (code) is the official call — play on (2xx), ball out of bounds, take the redirect (3xx), your foul (4xx), our injury timeout (5xx).

## The families

```text
1xx Informational   100 Continue (send the body) · 101 Switching Protocols · 103 Early Hints
2xx Success         200 OK · 201 Created (+Location) · 204 No Content · 206 Partial Content
3xx Redirection     301 Moved Permanently · 302/303 See Other · 304 Not Modified · 307/308 (keep method!)
4xx Client error    400 Bad Request · 401 Unauthorized · 403 Forbidden · 404 Not Found
                    409 Conflict · 422 Unprocessable · 429 Too Many Requests
5xx Server error    500 Internal Error · 502 Bad Gateway · 503 Unavailable (+Retry-After) · 504 Timeout
```

- **301/308 vs 302/303/307:** permanent vs temporary is about *cacheability*, not severity. 301/302/303 historically rewrite POST→GET; **307/308 preserve the method** — use them for method-sensitive redirects (API version moves).
- **401 vs 403:** unauthenticated (who are you? → login) vs unauthorised (I know you, answer's no). 404 doubles as "exists but you can't know that" to avoid leaking.
- **429 + 503 + `Retry-After`:** the polite backpressure trio — clients that honour them survive incidents; clients that retry instantly become the incident.
- Bodies are advisory; codes are contractual — `200` with `{"error": …}` breaks every retry/cache/monitoring rule downstream.

## Choosing correctly (API cheat sheet)

```text
GET ok → 200 (+ body)          POST created → 201 + Location
PUT upsert → 200/201           PATCH → 200/204      DELETE → 204 (or 200 + receipt)
Validation failed → 400/422    Version clash → 409  Idempotent replay → 200 original (see Idempotency)
Need cache recheck → 304       Rate-limited → 429 + Retry-After
```

---

## Practice (try before peeking)

1. A login with wrong password returns `403`. Correct the code and explain the distinction.
2. Moving `POST /v1/orders` to `/v2/orders` with a `302`. What breaks, and which code preserves the POST?
3. A duplicate webhook delivery (same idempotency key) arrives after the first succeeded. Which status + body?

<details><summary>Answers</summary>

1. `401 Unauthorized` — authentication failed (unknown or bad credentials; client should re-authenticate). `403` means authenticated-but-forbidden, which also leaks that the username exists.
2. `302` (and 301/303) historically rewrite the replay as GET — the order body is dropped. Use `307`/`308` to preserve method + body across the redirect.
3. Replay the original `200` (or `201`) with the original body — the operation executed once; the duplicate is acknowledged, not re-executed (see [[Idempotency]]).

</details>

---

**Common traps:**
- `200`-with-error-body — poisons [[HTTP Caching|caches]], retries, and alerting; use the real 4xx/5xx
- 301 for temporary moves — browsers cache permanents aggressively; temporary needs 302/307
- 500 for client mistakes (or 400 for server crashes) — misroutes blame and breaks retry budgets (retry 503/429/504, never 400/422)
- Exposing stack traces in 5xx bodies — log server-side, return a correlation id client-side

---

**Takeaway:** The code is the contract, the body is commentary — signal outcome in the number, explain it in the payload.


**Up:** [[HTTP_Index]]
