# QUIC

QUIC is a transport protocol over UDP that folds handshaking, TLS 1.3, multiplexing, and loss recovery into one layer — the foundation [[HTTP 3]] runs on, and a general TCP replacement for latency-sensitive traffic.

**The Intuition:** TCP+TLS is airport check-in with two queues (security, then passport) every single trip. QUIC is a frequent-flyer biometric gate — identity, encryption, and boarding verified in one step, and your boarding pass survives switching terminals (networks).

## What's inside one protocol

```text
TCP + TLS 1.2:   SYN → SYN-ACK → ACK → ClientHello → ... → data   (3-4 RTTs)
QUIC:            ClientHello+TLS+data intent in ONE flight          (1 RTT, 0 on resume)
```

- **UDP substrate:** no kernel TCP state machine — streams, congestion control, and retransmit live in userspace (iterate without OS upgrades), at the cost of higher per-byte CPU.
- **TLS 1.3 mandatory and fused:** handshake and key exchange are the same flight; almost all bytes (including most headers) are encrypted — middleboxes see far less than with TCP.
- **Independent streams:** loss recovery per stream — the property [[HTTP 3]] inherits; one dropped packet stalls one stream, not the connection.
- **Connection IDs:** routing key independent of IP+port → migration across Wi-Fi↔cellular, NAT rebinding survival.

## Beyond HTTP/3

- DNS-over-QUIC, SMB-over-QUIC, RTP/RTC experiments, VPN tunnels — anything that suffered TCP HOL or slow handshakes is a candidate.
- Shadows: UDP blocking/throttling on strict networks,放大 amplification abuse for DDoS reflection (servers must validate client addresses before big responses), and ossification risk as middleboxes learn to fingerprint QUIC.

```bash
# is QUIC even reachable from this network?
# (UDP/443 out must be open — many corporate firewalls drop it)
nc -u -v -z example.com 443
```

---

## Practice (try before peeking)

1. Why does QUIC run over UDP instead of just fixing TCP?
2. A phone on a train keeps its H3 download alive across cell towers; the same download over H2 restarts each handover. Which QUIC feature explains it?
3. A corporate user reports H3 sites hang but H2 works. First thing to check?

<details><summary>Answers</summary>

1. Middlebox ossification: firewalls, NATs, and accelerators hard-code assumptions about TCP wire behaviour, so new TCP options get stripped or blocked. UDP payloads are opaque to them — a new transport can actually deploy. Plus userspace iteration beats waiting for kernel rollouts.
2. Connection migration via connection IDs — the session key lives inside QUIC's encrypted header, not in the IP+port 4-tuple, so address changes don't kill the connection.
3. UDP/443 egress — the firewall likely blocks or throttles UDP. Confirm with a QUIC probe, then ensure Alt-Svc fallback to H2/TCP keeps the site reachable.

</details>

---

**Common traps:**
- Calling QUIC "HTTP/3" — QUIC is the transport; H3 is one application over it (like TCP vs H1.1)
- Assuming encryption kills debugging — it kills *passive* debugging; plan endpoint logging, qlog, and QUIC-aware captures
- Ignoring amplification limits in custom UDP protocols — QUIC's address-validation dance exists because naive UDP replies become DDoS cannons
- Benchmarking QUIC CPU against kernel TCP and declaring it slower — true per-byte today, but handshake/RTT savings dominate real page loads

---

**Takeaway:** QUIC re-implements transport for a mobile, lossy world — one encrypted handshake, independent streams, connections that outlive their IP.


**Up:** [[HTTP_Index]]
