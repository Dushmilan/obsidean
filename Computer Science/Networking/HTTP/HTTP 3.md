# HTTP 3

HTTP/3 is HTTP semantics mapped onto [[QUIC]] instead of TCP: independent streams over UDP with built-in TLS 1.3, so packet loss stalls only the stream it hits and connections migrate across networks.

**The Intuition:** HTTP/3 gives every motorway lane its own roadbed. A pothole in lane 3 (lost packet) no longer closes lanes 1, 2, and 4 — and if your car switches from Wi-Fi to 5G mid-journey, it's still the same trip, not a restart.

## H2 vs H3 in one picture

```text
H2:  streams 1,3,5,7 ──→ single TCP bytestream ──→ loss in packet 4 stalls ALL
H3:  stream 1 ──→ QUIC packet flow A ─╮ loss in A stalls stream 1 only
     stream 3 ──→ QUIC packet flow B ─╯ streams 3,5,7 sail on
```

- **Same semantics, new transport:** methods, [[HTTP Status Codes|status codes]], [[HTTP Headers|headers]], [[HTTP Caching|caching]] — untouched. Only framing + transport changed (again, like [[HTTP 2]] before it).
- **0-RTT resumption:** repeat visits can send data in the very first packet (with replay caveats — safe methods only).
- **Connection migration:** the connection is keyed by a connection ID, not IP+port — walk out of Wi-Fi range onto mobile and the transfer continues.
- **QPACK:** HPACK's successor, redesigned so header decoding never blocks on a lost packet from another stream.

## Costs and current reality

| Win | Price |
|---|---|
| No TCP HOL blocking | UDP is throttled/blocked on some corporate networks — fallback to H2 required |
| Faster handshakes (QUIC+TLS in 1 RTT, 0 on resume) | Middlebox/proxy ecosystem built for TCP must relearn (observation, shaping) |
| Per-stream flow control | CPU cost higher per byte (userspace QUIC); tuning still maturing |
| Migration across networks | Load balancers must route on connection IDs, not 4-tuples |

```bash
# test H3 support (needs a QUIC-capable curl):
curl -v --http3 https://example.com/ 2>&1 | grep -E "using HTTP3|QUIC"
# browsers: enable in chrome://flags or about:config, then check DevTools → Protocol column (h3)
```

---

## Practice (try before peeking)

1. Same lossy network: H2 page stalls entirely on one lost packet, H3 page barely hiccups. Why?
2. A user switches from office Wi-Fi to mobile data mid-download on H3 and it continues; on H2 it restarts. What identifies the connection in each case?
3. When should a site still keep H2 enabled alongside H3?

<details><summary>Answers</summary>

1. H2 multiplexes over one TCP bytestream — TCP guarantees in-order delivery, so everything behind the loss waits for retransmit. H3 streams are independent QUIC flows — retransmit blocks only the stream whose packet died.
2. H2/TCP: the 4-tuple (src IP, src port, dst IP, dst port) — any change is a new connection. H3/QUIC: a connection ID inside the encrypted header — the tuple can change and the server still recognises the session.
3. Always, for now: some networks block or deprioritise UDP, some clients lack QUIC, and intermediaries (corporate proxies, old LBs) only speak TCP. Serve H3 preferred with H2 (and 1.1) fallback via ALPN/Alt-Svc.

</details>

---

**Common traps:**
- Assuming H3 helps clean networks much — on low-loss links H2 and H3 are near-identical; H3 shines under loss and mobility
- Forgetting UDP fallback — a UDP-only deployment is unreachable from restrictive networks; keep TCP paths alive
- Using 0-RTT for non-[[Idempotency|idempotent]] requests — replayed early data can double-execute; restrict 0-RTT to safe methods
- Reading "QUIC encrypts everything" as "no observability needed" — operators lose TCP-level insight; plan QUIC-aware monitoring

---

**Takeaway:** HTTP/3 keeps the message, replaces the road — loss and network-hops stop being page-load catastrophes.


**Up:** [[HTTP_Index]]
