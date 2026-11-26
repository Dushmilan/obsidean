# Keep Alive and Persistent Connections

Keep-alive (persistent connections) reuses one TCP (+TLS) connection for multiple sequential HTTP requests instead of handshaking anew each time — the single biggest [[HTTP 1.1]]-era latency win, and the default ever since.

**The Intuition:** Keep-alive is keeping the phone line open for the whole conversation instead of hanging up and redialling after every sentence. Same call, many questions — the dialling time (handshake) is paid once.

## What it saves

```text
WITHOUT (HTTP/1.0 default):   TCP handshake + TLS handshake + GET + close   × N requests
WITH (1.1 default):           TCP handshake + TLS handshake, then GET, GET, GET… on one socket
Savings per extra request:    1–3 RTTs (100ms+ on mobile TLS) + slow-start + sockets
```

- **1.0:** closed by default; `Connection: keep-alive` opts in.
- **1.1+:** persistent by default; `Connection: close` opts *out*. Servers bound it with timeouts (`Keep-Alive: timeout=5, max=100`) and idle eviction.
- Interaction with framing: 1.1 reuses *sequentially* (see [[Connection Multiplexing]] for H2/H3's concurrent upgrade); pipelining tried concurrency and failed.

## Tuning knobs (both sides)

```text
Client:  Connection: keep-alive          (usually implicit)
Server:  Keep-Alive: timeout=5, max=100  (idle seconds, requests per conn)
         Connection: keep-alive
Node:    server.keepAliveTimeout = 5000; server.headersTimeout = 60000
```

- **Idle timeout vs `headersTimeout`:** the classic Node footgun — a load balancer's idle timeout longer than the server's produces `ECONNRESET` on reused sockets; keep server > LB, and `headersTimeout` > `keepAliveTimeout`.
- **Pool sizing:** clients (agents, sidecars) cap sockets per host; too small = queueing, too large = server fd exhaustion.
- **Interaction with [[HTTP Caching|caching]] and [[HTTP Cookies|cookies]]:** reuse is orthogonal — cached responses skip the socket entirely; cookies ride whichever socket is reused.

---

## Practice (try before peeking)

1. Each API call pays ~250ms of handshake on mobile but only 20ms of transfer. 10 sequential calls take ~2.7s. What single change collapses this, and to roughly what?
2. Behind a load balancer, reused connections randomly get `ECONNRESET`. Timeouts implicated — which ordering fixes it?
3. Why didn't keep-alive alone fix 1.1's need for 6 parallel connections?

<details><summary>Answers</summary>

1. Enable keep-alive (1.1 default — check nothing disables it): one handshake (~250ms) + 10×20ms transfers ≈ 450ms. The handshakes were the cost, not the bytes.
2. Server `keepAliveTimeout` must exceed the LB's idle timeout (with `headersTimeout` above both). Otherwise the server closes a socket the LB still considers reusable, and the next pooled request dies.
3. Keep-alive serialises: requests still go one-at-a-time per socket. Six sockets give six parallel lanes; true concurrency on one socket needed H2 multiplexing.

</details>

---

**Common traps:**
- `Connection: close` left in a hot path (debug code, old proxy default) — silently re-handshakes every request
- Server/LB timeout inversion — the `ECONNRESET`-on-reuse ghost; always order server > LB
- Assuming keep-alive = multiplexing — sequential reuse still head-of-line blocks per socket; concurrency needs [[HTTP 2]]/[[HTTP 3]]
- Holding pooled sockets to dying backends — drain + close idle conns on deploy, or rolling restarts spray failures

---

**Takeaway:** Handshake once, ask many times — keep-alive spends connection cost once per conversation instead of once per sentence.


**Up:** [[HTTP_Index]]
