# HTTP Headers

Headers are the case-insensitive `Name: value` metadata lines on every [[HTTP Request and Response Model|request and response]] — they negotiate formats, control [[HTTP Caching|caching]], carry auth and cookies, and describe the body without being the body.

**The Intuition:** Headers are the envelope around your letter: address, postage class, "fragile", "do not bend", return address. The letter (body) matters most, but the envelope decides how it's sorted, stored, and whether it's even delivered.

## The essential set (memorise these)

```text
REQUEST:
Host: api.example.com                (which virtual host — mandatory in 1.1+)
Authorization: Bearer <token>        (who you are)
Accept: application/json             (what you want back — see Content Negotiation)
Content-Type: application/json       (what you're sending)
Content-Length: 218 | Transfer-Encoding: chunked
Cookie: session=abc123               (state — see HTTP Cookies)
If-None-Match: "v3"                  (conditional GET — see HTTP Caching)
User-Agent: ...  Referer: ...  Origin: ...   (client context, CORS-relevant)

RESPONSE:
Content-Type: application/json; charset=utf-8
Cache-Control: public, max-age=3600  (caching orders)
ETag: "v3"  Last-Modified: Tue, ...  (validators)
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax
Location: /new-path                  (with 3xx)
Access-Control-Allow-Origin: https://app.example.com  (CORS verdict)
```

## Rules that bite

- **Case-insensitive names, case-sensitive values** (mostly): `content-type` ≡ `Content-Type`, but `application/JSON` may not equal `application/json` — normalise.
- **Request vs response vs both:** `Accept` is request-only, `Set-Cookie` response-only, `Content-Type`/`Cache-Control` either side with mirrored meanings.
- **Custom headers:** prefix `X-` is deprecated — use meaningful names (`Request-Id`, `Idempotency-Key`); proxies may strip unknown ones unless configured.
- **Size limits:** servers cap total header bytes (~8–16KB typical) — stuffing JWTs + cookies + tracing IDs can tip into `431 Request Header Fields Too Large`.
- **Security set (set by default, verify):** `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`.

```bash
# inspect the envelope:
curl -sI https://example.com/                 # response headers only
curl -s -D - -o /dev/null https://example.com/ # headers + status, no body
```

---

## Practice (try before peeking)

1. A `fetch()` POST sends JSON but the server says "unsupported media type". Which header is wrong or missing?
2. The browser blocks your frontend calling `api.example.com` from `app.example.com`. Which response header decides this?
3. Requests start failing with `431`. Nothing changed in the body — what grew?

<details><summary>Answers</summary>

1. `Content-Type` — it must be `application/json` so the server parses the body as JSON. `Accept` describes what you want *back*; `Content-Type` describes what you *sent*.
2. `Access-Control-Allow-Origin` (CORS) — the browser enforces the server's verdict; the request may even have succeeded server-side while the browser withholds the response.
3. The headers — accumulated cookies, oversized JWTs, or sprawling trace context. Trim cookie scope (`Path`, expiry), shorten tokens, or raise the server's header limit deliberately.

</details>

---

**Common traps:**
- Confusing `Accept` with `Content-Type` — one advertises the reply you want, the other labels the body you sent
- Reading `User-Agent`/`Referer` as trustworthy — client-controlled, spoofable, sometimes absent; never authorise on them
- Logging all headers verbatim — `Authorization` and `Cookie` are secrets; redact before they hit disks and dashboards
- Assuming headers are private on the wire — without TLS every header (including cookies) is plaintext to the network

---

**Takeaway:** Headers are HTTP's control plane — small lines that decide format, freshness, identity, and access before a body byte matters.


**Up:** [[HTTP_Index]]
