# TLS/SSL Handshake

TLS (and its deprecated predecessor SSL) is how plain HTTP becomes HTTPS — it proves the server is who it claims to be, then negotiates encrypted keys so everything after can be sent privately. No handshake = no identity check, no encryption.

**The Intuition:** Think of it like meeting a courier with a sealed briefcase. First you check their ID badge (certificate, signed by someone you trust). Then you agree on a secret combination for the briefcase (session keys) using a loud conversation eavesdroppers can't use — shouting paint colors to mix (Diffie-Hellman) or handing over a locked box only they can open (RSA key exchange). After that, you just use the fast combination lock (symmetric encryption) for everything.

## What it solves

1. **Authentication** — am I talking to `example.com`, not an imposter? (certificates + CA chain)
2. **Confidentiality** — can anyone reading the wire understand it? (symmetric session keys)
3. **Integrity** — was anything tampered with? (MAC / AEAD tags)

SSL 2.0/3.0 are dead and insecure. TLS 1.2 is widespread, TLS 1.3 (RFC 8446, 2018) is faster and removes legacy cruft. Always prefer 1.2+ with 1.3 enabled.

## Core ingredients

| Piece | Role |
|-------|------|
| Certificate (X.509) | Server's public key + identity (`CN`/`SAN`), signed by a CA. Client verifies chain to a trusted root. |
| CA chain | `leaf → intermediate(s) → root`. Server sends leaf + intermediates; client holds roots. |
| Cipher suite | The agreed recipe, e.g. `TLS_AES_128_GCM_SHA256` (TLS 1.3) or `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` (TLS 1.2). Covers key exchange + auth + bulk cipher + hash. |
| SNI | Client sends hostname in clear in `ClientHello` so one IP can serve many certs. |
| ALPN | Negotiates `h2` vs `http/1.1` inside the handshake. |

## TLS 1.2 handshake (full, ~2-RTT)

```text
Client                                              Server
  ---- ClientHello (version, random_C, cipher suites, SNI, ALPN) ---->
                     <---- ServerHello (chosen cipher, random_S) ----
                     <---- Certificate (leaf + chain) ---------------
                     <---- ServerKeyExchange (ECDHE params) ---------
                     <---- ServerHelloDone --------------------------
  ---- ClientKeyExchange (ECDHE public) + ChangeCipherSpec + Finished ->
                     <---- ChangeCipherSpec + Finished ---------------
  ==== encrypted application data (symmetric keys) ====
```

1. **Hello:** agree version + cipher + exchange randoms (`random_C`, `random_S` prevent replay).
2. **Auth:** server sends cert; client verifies chain, hostname (SAN), expiry, revocation (OCSP/CRL).
3. **Key exchange:** with ECDHE, both sides combine private + peer public to derive `pre-master secret` — eavesdropper sees only publics. RSA key transport (no forward secrecy) is legacy.
4. **Finished:** both sides send MAC of transcript under new keys — confirms no tampering, handshake done.

Cost: 2 round trips before first byte. Session resumption (session IDs/tickets) can shortcut this on reconnect.

## TLS 1.3 handshake (1-RTT, the modern default)

```text
Client                                              Server
  ---- ClientHello (random_C, key_share, suites, SNI, ALPN) --------->
                     <---- ServerHello (key_share) + EncryptedExtensions
                          + Certificate + CertificateVerify + Finished --
  ---- Finished ----------------------------------------------------->
  ==== application data ====
```

Key changes:
- Client **guesses** and sends a `key_share` upfront — server picks it, so keys are ready after 1 RTT.
- Everything after `ServerHello` is encrypted.
- Removed: RSA key transport, static DH, CBC-only suites, renegotiation, compression — smaller attack surface.
- `CertificateVerify` proves server owns the cert's private key (signs transcript).
- **0-RTT resumption** possible (replayable — only safe for idempotent GETs, enable carefully).
- **Forward secrecy is mandatory** — compromise of long-term key doesn't decrypt past sessions.

## In Node.js

```js
import https from 'node:https';
import fs from 'node:fs';

// Server — needs cert + private key (from Let's Encrypt, mkcert for local)
const server = https.createServer({
  cert: fs.readFileSync('cert.pem'),
  key: fs.readFileSync('key.pem'),
  minVersion: 'TLSv1.2', // allow 1.2 + 1.3
}, (req, res) => {
  res.end('secure hello');
});
server.listen(443);

// Client — Node verifies chain + hostname by default. Never disable in prod:
// rejectUnauthorized: false  // <-- MITM hole, only for local debugging
```

Check what negotiated: `req.socket.getCipher()` → `{ name: 'TLS_AES_256_GCM_SHA384', version: 'TLSv1.3' }`.

## Practice (try before peeking)

1. What are the 3 jobs of the handshake?
2. Why is ECDHE preferred over RSA key transport?
3. What does SNI solve, and what leaks about it?

<details><summary>Answers</summary>

1. Authenticate the server (cert chain), negotiate session keys (confidentiality), confirm integrity (Finished MAC).
2. ECDHE gives forward secrecy — each session gets fresh ephemeral keys. With RSA transport, stealing the server private key decrypts all past captures.
3. SNI lets one IP/port serve many domains by sending the hostname in `ClientHello`. It leaks the hostname in clear (ECH — Encrypted Client Hello — fixes this, still rolling out).

</details>

---

**Common traps:**
- Expired / wrong-SAN cert, or forgetting to send the intermediate chain — clients fail closed
- Supporting TLS 1.0/1.1 or weak ciphers for "compat" — opens POODLE/BEAST/ROBOT-class attacks
- `rejectUnauthorized: false` or `process.env.NODE_TLS_REJECT_UNAUTHORIZED=0` left in production
- Terminating TLS at a load balancer then forwarding plain HTTP internally without securing that hop
- Confusing TLS (transport encryption) with auth (JWT/session) — you need both

---
*One-liner: verify who you're talking to with certs, agree ephemeral keys in the open, then speak symmetric.*
