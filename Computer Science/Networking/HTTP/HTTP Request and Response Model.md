# HTTP Request and Response Model

HTTP is a stateless request/response protocol: the client sends a request message (method + target + headers + optional body), the server returns a response message (status + headers + optional body), and neither side remembers the exchange afterward.

**The Intuition:** HTTP is passing notes in class. Each note is self-contained — who it's for, what you want, the details — and each reply is self-contained too. The teacher (server) has no memory of your last note; if context matters, you must write it on the note itself (headers, cookies, body).

## Anatomy of the exchange

```text
GET /api/users?page=2 HTTP/1.1          ← request line: METHOD TARGET VERSION
Host: api.example.com                   ← headers: metadata, one per line
Accept: application/json
Cookie: session=abc123
                                        ← blank line ends headers
                                        ← (optional body for POST/PUT/PATCH)
---
HTTP/1.1 200 OK                         ← status line: VERSION STATUS REASON
Content-Type: application/json          ← response headers
Content-Length: 48
Set-Cookie: prefs=dark; Max-Age=86400
                                        ← blank line
{"users":[{"id":1},{"id":2}]}           ← body
```

- **Request line:** [[HTTP Methods and Semantics|method]] + target (path + query) + version. The method names the intent; the target names the resource.
- **Headers:** case-insensitive `Name: value` pairs describing the message (see [[HTTP Headers]]). Both directions use them.
- **Body:** optional bytes, described by `Content-Type` + `Content-Length` (or chunked). GET/HEAD/DELETE usually have none; POST/PUT/PATCH usually do.
- Statelessness is total: login sessions, carts, and "remember me" are all bolted on via [[HTTP Cookies]] or tokens — the protocol itself forgets.

## The lifecycle around the messages

```text
1. Connect      TCP (+TLS) to host:port — see [[HTTP 1.1]], [[QUIC]]
2. Send request client → server, exactly one response owed
3. Server routes method+path → handler (see [[HTTP Servers and the Request Lifecycle]])
4. Send response status + headers + body, e.g. [[HTTP Status Codes|200 / 404 / 500]]
5. Close or reuse  [[Keep Alive and Persistent Connections|keep-alive]] decides
```

- One request → exactly one response. A handler that never responds hangs the client; one that responds twice crashes (`ERR_HTTP_HEADERS_SENT`).
- Responses are **not** pushed unasked (except H2 push, now deprecated, and H3 equivalents) — if the client wants updates it polls, long-polls, or upgrades to WebSocket/SSE.
- Proxies and CDNs may sit in the middle, reading and even answering from [[HTTP Caching|cache]] without ever reaching origin.

---

## Practice (try before peeking)

1. Where does "who is logged in" live in an HTTP exchange, given the protocol is stateless?
2. A POST returns `201` with a `Location: /api/users/7` header. What is each piece telling the client?
3. Why can a CDN answer your GET without contacting the origin server, and why can't it do that for an ordinary POST?

<details><summary>Answers</summary>

1. Nowhere in the protocol itself — it rides *on* the messages: a `Cookie`/`Authorization` request header carrying a session id or token, which the server looks up per request.
2. `201` = a new resource was created ([[HTTP Status Codes]] family 2xx); `Location` gives its address. The client learns both the outcome (created, not merely OK) and where to find the result.
3. GET is safe and cacheable, so a stored response can be replayed (see [[HTTP Caching]]). POST is neither safe nor routinely cacheable — replaying a stored POST could duplicate a side effect, so it must reach origin unless explicitly marked cacheable.

</details>

---

**Common traps:**
- Treating HTTP as a conversation — there is no conversation, only independent exchanges; every request must carry its own auth/context
- Putting sensitive data in the target (URLs leak into logs, history, `Referer`) — bodies and headers exist for a reason
- Assuming the response body explains the outcome — the status code is the machine-readable verdict; bodies are advisory
- Forgetting the blank line between headers and body when hand-crafting messages — the most common raw-socket bug

---

**Takeaway:** HTTP is amnesiac by design — self-contained requests in, self-contained responses out, all memory bolted on top.


**Up:** [[HTTP_Index]]
