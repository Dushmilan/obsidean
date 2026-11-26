# HTTP 2

HTTP/2 keeps all of HTTP/1.1's semantics but replaces text framing with binary frames over a single TCP connection, adding [[Connection Multiplexing|multiplexed streams]], header compression (HPACK), and server push (since abandoned).

**The Intuition:** HTTP/2 turns the single-lane drive-through into a multi-lane motorway inside one tunnel. Cars (streams) interleave freely instead of queueing — one slow truck no longer blocks the ambulances behind it (at the HTTP layer, at least).

## What changed (and what didn't)

```text
SAME as 1.1:  methods, status codes, headers, cookies, caching, content negotiation
NEW:          binary framing | streams | HPACK | flow control | (push — dead)
TRANSPORT:    still TCP (+TLS in practice — h2c cleartext exists, browsers refuse it)
```

- **Frames:** every message is chopped into small binary `HEADERS` / `DATA` / `PRIORITY` / `RST_STREAM` frames, each tagged with a stream id. Both directions interleave on one socket.
- **HPACK:** headers (very repetitive: `user-agent`, cookies) are indexed per connection — first occurrence sends full text, repeats send a table index. Typical header overhead drops ~80%.
- **Flow control per stream + connection:** a greedy download can't starve parallel API calls on the same connection.
- **Server push:** server could pre-send assets unasked — killed by poor cache interaction and complexity; use `103 Early Hints` / preload instead.

## The remaining flaw: TCP head-of-line blocking

```text
H2 multiplexing:   stream 1,3,5,7 share TCP packets 1..N
                   packet 4 LOST → TCP must retransmit before delivering 5..N
                   → ALL streams stall (transport-level HOL), even though H2 framed them independently
```

- H2 fixed HTTP-level blocking (slow response no longer blocks the lane) but kept TCP-level blocking (one lost packet stalls everything on that connection).
- On clean networks H2 is dramatically faster than 1.1's 6-connection hack; on lossy networks (mobile, Wi-Fi) the single-connection gamble can lose — the exact pain [[HTTP 3]] + [[QUIC]] were built to end.

```bash
# negotiate h2 and watch one connection serve everything:
curl -v --http2 https://example.com/ 2>&1 | grep -E "using HTTP2|ALPN"
```

---

## Practice (try before peeking)

1. Why do domain sharding and asset spriting *hurt* on an H2 site?
2. An H2 page loads 50 assets in one connection over lossy hotel Wi-Fi and stalls badly; the same page over 1.1 with 6 connections felt smoother. Explain.
3. The app relies on H2 server push for critical CSS. It breaks in 2026 browsers — what replaced it?

<details><summary>Answers</summary>

1. Sharding exists to work around 1.1's 6-connection limit; on H2 every shard is a *separate* connection needing its own handshake + HPACK table + congestion window — pure overhead. One origin, one connection multiplexes best.
2. TCP head-of-line blocking: all 50 streams share one TCP bytestream, so one lost packet freezes every stream until retransmit. H1.1's 6 connections isolate loss — a stalled lane blocks only its own assets.
3. `103 Early Hints` + `<link rel=preload>` / modulepreload: the server hints what to fetch while rendering, and the *client* decides from cache state. Push guessed wrong (sending bytes the client already cached) and couldn't be un-sent.

</details>

---

**Common traps:**
- Serving H2 over cleartext and expecting browsers to use it — they won't; H2 in the wild means H2+TLS via ALPN
- Keeping 1.1-era sharding/concat pipelines after enabling H2 — measure, then delete them
- Assuming multiplexing = free concurrency server-side — streams still share one congestion window and your handler threads; backpressure and limits (`MAX_CONCURRENT_STREAMS`) still bite
- Building on server push in new code — deprecated/removed; hints + preload is the path

---

**Takeaway:** HTTP/2 multiplexed the lanes but kept the single TCP road — fast until one pothole (packet loss) stops all traffic.


**Up:** [[HTTP_Index]]
