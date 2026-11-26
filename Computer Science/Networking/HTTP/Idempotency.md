# Idempotency

An operation is idempotent if repeating it has the same effect as doing it once — the property that makes retries safe, and the reason [[HTTP Methods and Semantics|PUT and DELETE]] (and keyed POSTs) survive flaky networks while bare POSTs don't.

**The Intuition:** Idempotency is an elevator button. Press once or ten times — the elevator comes to your floor, not ten elevators. A non-idempotent POST is a vending machine coin slot: every press takes another coin.

## Idempotent vs safe (different axes)

| Method | Safe (no state change) | Idempotent (repeat = once) | Retry freely? |
|---|---|---|---|
| GET / HEAD / OPTIONS | yes | yes | yes |
| PUT / DELETE | no | **yes** | yes |
| POST (bare) | no | **no** | **no** — may duplicate |
| POST + `Idempotency-Key` | no | **yes by key** | yes — server dedupes |

```text
Client → POST /charges  Idempotency-Key: k-9f2   → server executes, stores (k-9f2 → receipt 200)
Network drops the reply… client retries same key:
Client → POST /charges  Idempotency-Key: k-9f2   → server replays stored receipt, executes NOTHING
```

- **Key mechanics:** server stores key→response (with TTL, scoped per endpoint/user); in-flight duplicates either queue behind the first or get `409 Conflict` — never double-execute.
- **DELETE's edge:** deleting twice yields `204` then `404` — still idempotent (state after N calls ≡ after 1: gone), even though the *code* differs (see [[HTTP Status Codes]]).
- **Natural keys count:** `PUT /users/7` is idempotent by URL; `POST /transfer {clientTxId}` by body dedupe — the mechanism varies, the guarantee doesn't.

## Retry policy that follows from it

```text
Retry (with backoff + Retry-After):  GET HEAD PUT DELETE OPTIONS, keyed POSTs
Never blind-retry:                   bare POST (charge, enqueue, send-mail)
```

---

## Practice (try before peeking)

1. A payment POST times out — unknown if it executed. Retry naively? What's the safe design?
2. `DELETE /files/9` returns `204`, repeated returns `404`. Idempotent or not?
3. Two different clients coincidentally send the same `Idempotency-Key`. What goes wrong, and how do you scope keys?

<details><summary>Answers</summary>

1. Never blind-retry — it may double-charge. Safe design: send an `Idempotency-Key` with the first attempt; retries replay the stored receipt instead of re-executing. (Read-before-write checks race; keys don't.)
2. Idempotent — the *effect* converges (file gone after one or many calls). Status codes may differ across repeats; idempotency constrains state, not the code.
3. Cross-talk: client B gets client A's receipt. Scope keys per (account, endpoint) and require server-generated or namespaced keys (prefix per client), with TTLs so the keyspace can't collide forever.

</details>

---

**Common traps:**
- "PUT is safe" — safe means no side effects (GET); idempotent means repeatable effects (PUT overwrites — an effect, but a stable one)
- Keys without TTL/storage bounds — the dedupe table grows forever; expire keys (24h typical for payments)
- Deduping on body hash alone — identical bodies from distinct intents (two separate $5 tips) collapse wrongly; the key must be client-supplied per *intent*
- Retrying 4xx blindly — `400/422` won't heal on retry; only `429/503/504`/timeouts (and only for idempotent work) deserve another attempt

---

**Takeaway:** Design every mutation for the retry that will come — idempotent by method or by key, never by luck.


**Up:** [[HTTP_Index]]
