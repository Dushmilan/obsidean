# HTTP 1.1

HTTP/1.1 is the text-based, one-request-at-a-time-per-connection version of HTTP: human-readable messages over TCP, with [[Keep Alive and Persistent Connections|persistent connections]] and pipelining attempted but head-of-line blocking intrinsic to its design.

**The Intuition:** HTTP/1.1 is a single-lane drive-through with a polite rule — one car orders, pays, leaves, then the next. You can keep the lane open for your whole family (keep-alive), but nobody overtakes; one slow order stalls everyone behind it.

## What 1.1 looks like on the wire

```text
GET /logo.png HTTP/1.1
Host: example.com              ← mandatory in 1.1 (virtual hosting!)
Connection: keep-alive

---
HTTP/1.1 200 OK
Content-Type: image/png
Content-Length: 12403
(or Transfer-Encoding: chunked — stream without knowing the size upfront)
```

- **Text framing:** methods, paths, headers, and status all readable in telnet/curl — debuggable, but verbose to parse.
- **`Host` header required:** lets one IP serve many sites (virtual hosts); its absence is a `400`.
- **One outstanding request per connection** (without pipelining): the client must wait for the full response before reusing that socket.

## 1.1's performance story: workarounds for a serial protocol

| Mechanism | Idea | Fate |
|---|---|---|
| `Connection: keep-alive` | reuse one TCP for many sequential requests (see [[Keep Alive and Persistent Connections]]) | default-on; the big 1.1 win over 1.0 |
| Pipelining | send N requests without waiting | **dead** — buggy proxies + servers answered out of order; disabled everywhere |
| 6-connections-per-host | browsers open ~6 parallel TCP lanes to dodge serial stalls | the real-world hack; multiplies handshakes + server sockets |
| Domain sharding / sprites / concat | fewer requests = fewer serial waits | obsolete under [[HTTP 2]] multiplexing |

```bash
# watch 1.1 reuse one connection for two requests:
curl -v --http1.1 https://example.com/ https://example.com/logo.png 2>&1 | grep -E "^(> GET|HTTP/|* Connection)"
```

## Why it still matters

- The baseline everything else is measured against — [[HTTP 2]] and [[HTTP 3]] keep its methods, status codes, headers, and semantics byte-for-byte; they only change *framing and transport*.
- Still dominant for APIs, webhooks, and origin fetches where one-at-a-time is fine.
- Debugging lingua franca: `curl --http1.1`, telnet, and proxy inspectors all speak it fluently.

---

## Practice (try before peeking)

1. A page needs 60 tiny assets over HTTP/1.1 with 6 connections per host. Why does latency dominate even on fast bandwidth?
2. Your hand-written request `GET / HTTP/1.1` with no headers gets `400`. What's missing?
3. Why did browsers open 6 parallel connections instead of just pipelining on one?

<details><summary>Answers</summary>

1. Serial-per-connection + handshake cost: each lane serves ~10 assets sequentially with a full request/response round trip each, and new TCP (+TLS) handshakes add RTTs before any byte flows. Latency × round trips, not bandwidth, is the bottleneck.
2. The `Host` header — mandatory in 1.1 so the server can pick the virtual host. Minimum legal request is `GET / HTTP/1.1` + `Host: x`.
3. Pipelining was broken in practice ( intermediaries reordered or dropped pipelined requests, and one slow response still blocked the lane). Parallel connections were ugly but reliable — true parallelism only arrived with [[Connection Multiplexing]] in H2.

</details>

---

**Common traps:**
- Disabling keep-alive "for simplicity" — every request then pays a fresh TCP+TLS handshake (100ms+ each)
- Assuming requests on one connection run concurrently — in 1.1 they never do; concurrency means more connections
- Hand-rolling a 1.1 server and forgetting `Content-Length`/chunked framing — clients hang waiting for a body end that never comes
- Optimising with sharding/sprites on an H2/H3 site — reverses the multiplexing advantage; undo these when upgrading

---

**Takeaway:** HTTP/1.1 nailed the semantics and serialised the transport — everything since is about shipping the same messages faster.


**Up:** [[HTTP_Index]]
