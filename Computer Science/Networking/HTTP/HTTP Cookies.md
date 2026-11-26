# HTTP Cookies

Cookies are small server-set, browser-stored key-values returned automatically on later requests — HTTP's standard bolt-on memory for sessions, preferences, and tracking on top of a stateless protocol.

**The Intuition:** Cookies are a coat-check ticket. First visit, the counter hands you a numbered stub (`Set-Cookie`); every return, you flash the stub and get your coat (session, cart, theme) without reintroducing yourself.

## The wire dance

```text
Server →  Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Max-Age=86400; Path=/
Browser stores (scoped by Domain/Path), then auto-attaches:
Client →  Cookie: session=abc123; prefs=dark
```

- Scoping: `Domain=.example.com` shares across subdomains; `Path=/api` restricts; no `Expires`/`Max-Age` = session cookie (dies with the browser), with = persistent.
- Capacity ~4KB per cookie, ~dozens per domain — they ride *every* matching request, so bytes here tax every round trip.
- `Cookie` (request) vs `Set-Cookie` (response) — see [[HTTP Headers]]; one header can carry many cookies, but each `Set-Cookie` sets exactly one.

## The three security flags (non-negotiable defaults)

| Flag | Stops | How |
|---|---|---|
| `HttpOnly` | XSS theft | hidden from `document.cookie` |
| `Secure` | sniffing | HTTPS-only transport |
| `SameSite=Lax/Strict` | CSRF | withheld on cross-site requests (`None` requires `Secure`) |

- Sign server-side (`HMAC`) for tamper-evidence — signing ≠ encryption; readable values stay readable.
- Secrets don't belong in cookie *values* — store a random session id, keep the data server-side. (Node mechanics: [[Cookies]].)

## Cookies vs the alternatives

| | Cookies | `localStorage` | Auth header (Bearer) |
|---|---|---|---|
| Sent automatically | yes | no (JS must attach) | no (JS must attach) |
| XSS exposure | blockable via `HttpOnly` | always readable | always readable |
| CSRF exposure | yes (needs `SameSite` + token) | no | no |
| Size | ~4KB | ~5MB | header limits apply |

---

## Practice (try before peeking)

1. Why does `SameSite=Lax` still send the cookie when clicking a link from another site, but not on that site's cross-origin `fetch()` POST?
2. An injected script exfiltrates `document.cookie` and steals sessions. Which flag was missing?
3. Why is storing the user object (name, role, balance) directly in a cookie worse than storing a session id?

<details><summary>Answers</summary>

1. `Lax` deliberately preserves top-level navigation (plain links must work across the web) while blocking ambient authority on state-changing sub-requests — the CSRF-relevant case.
2. `HttpOnly` — it removes cookies from the DOM API, so XSS can't read them (the request still sends them; theft via script is what it stops).
3. Client-visible and client-mutable: readable by the user, replayable, size-taxed on every request, and trusted only if signed/encrypted. A random id keeps authority server-side where it can be revoked.

</details>

---

**Common traps:**
- `SameSite=None` without `Secure` — browsers reject it outright
- No `Path`/`Domain` scoping — cookies spray to static assets and subdomains, bloating requests (serve statics cookie-less)
- `localStorage` for session tokens "to avoid CSRF" — trades CSRF for unmitigable XSS theft; `HttpOnly` cookies + SameSite + anti-CSRF tokens remain the safer default
- Forgetting rotation/expiry on logout or privilege change — stolen cookies stay valid until they die server-side

---

**Takeaway:** Cookies are HTTP's memory — tiny, automatic, and safe only with `HttpOnly` + `Secure` + `SameSite` and secrets kept server-side.


**Up:** [[HTTP_Index]]
