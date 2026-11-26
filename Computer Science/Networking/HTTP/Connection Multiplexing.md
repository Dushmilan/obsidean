# Connection Multiplexing

Multiplexing interleaves many independent HTTP request/response streams on one connection so a slow response never blocks the others — the core trick of [[HTTP 2]] (over TCP) and [[HTTP 3]] (over [[QUIC]]).

**The Intuition:** Multiplexing is a group chat versus walkie-talkie protocol. [[HTTP 1.1]] is the walkie-talkie ("over" — one speaker at a time); multiplexing is the chat where everyone's messages interleave and threads stay coherent by label (stream id).

## How it works

```text
H1.1 (serial):   req A ──→ wait ──→ resp A ──→ req B ──→ wait ──→ resp B
H2/H3 (muxed):   req A ─┐
                 req B ─┼─→ frames tagged [A][B][C] interleaved ─→ resp B completes first, A follows
                 req C ─┘   (order of completion is free)
```

- **Streams:** each exchange gets an id; frames (`HEADERS`, `DATA`, `RST_STREAM`, `PRIORITY`) carry it. Either side opens streams; either side kills one with `RST_STREAM` without touching the connection.
- **Flow control:** per-stream + per-connection windows — one huge download throttles itself instead of starving sibling API calls.
- **Prioritisation:** client hints (H2 priorities, H3 `PRIORITY_UPDATE`) rank render-blocking CSS above below-fold images; servers schedule accordingly.
- Limits exist: `MAX_CONCURRENT_STREAMS` (often ~100) — stream 101 queues, it doesn't fail.

## H2 vs H3 multiplexing

| | H2 over TCP | H3 over QUIC |
|---|---|---|
| HTTP-level blocking | fixed | fixed |
| Transport-level blocking | **remains** — one lost TCP packet stalls all streams | **gone** — loss stalls only its stream |
| Header compression | HPACK (head-of-line-prone) | QPACK (loss-resilient) |
| Best terrain | clean broadband | lossy / mobile / long-haul |

---

## Practice (try before peeking)

1. 50 assets load over one H2 connection; one response is a 5MB hero video and API calls sharing the connection feel sluggish. Which mechanism should prevent this, and what might be misconfigured?
2. Why does moving from 6×H1.1 connections to 1×H2 connection sometimes *reduce* throughput on lossy Wi-Fi?
3. A stream's handler throws mid-response. How do you fail that request without killing the other 99?

<details><summary>Answers</summary>

1. Per-stream flow control — the video stream's window should bound it so API frames interleave. If the server ignores windows/priorities (or the client never prioritises), the bulk stream hogs the connection.
2. Fate-sharing under TCP: six connections isolate loss (one stalled lane, five moving); one H2 connection shares a single TCP bytestream, so one loss freezes all 50 streams until retransmit. H3 removes this penalty.
3. `RST_STREAM` (reset that stream) — the framing layer cancels one exchange; the connection and siblings continue untouched. Never close the connection for one bad stream.

</details>

---

**Common traps:**
- Treating streams as free threads — they share one congestion window and your server's handler pool; unbounded streams = self-DDoS
- Porting 1.1 sharding/concat to a muxed world — extra connections now cost handshakes and HPACK/QPACK tables for zero gain
- Ignoring `MAX_CONCURRENT_STREAMS` — clients that spray streams see queueing that looks like latency; budget streams like connections
- Assuming H2 multiplexing fixes loss — it fixes *serial* blocking only; loss needs H3/QUIC

---

**Takeaway:** Multiplexing shares one connection among many conversations — labels keep them straight, flow control keeps them fair.


**Up:** [[HTTP_Index]]
