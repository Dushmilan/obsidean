# HTTP Methods and Semantics

HTTP methods name the *intent* of a request — GET reads, POST creates/acts, PUT replaces, PATCH partially updates, DELETE removes, plus HEAD/OPTIONS/TRACE for metadata — and each carries guarantees (safety, [[Idempotency|idempotency]], cacheability) that caches, proxies, and retry logic depend on.

**The Intuition:** Methods are verbs on a library slip: BROWSE the shelf (GET), DONATE a new book (POST), REPLACE a damaged copy (PUT), FIX a torn page (PATCH), DISCARD a copy (DELETE). The librarian (server) treats each verb by different rules — some never change the collection, some are safe to repeat.

## The core table (memorise the guarantees)

| Method | Intent | Safe | Idempotent | Cacheable | Body |
|---|---|---|---|---|---|
| GET | read a representation | yes | yes | **yes** | no |
| HEAD | GET without the body | yes | yes | yes | no |
| OPTIONS | what is allowed? (CORS preflight) | yes | yes | no | no |
| POST | create / trigger processing | no | **no** (unless keyed) | no (rarely) | **yes** |
| PUT | replace whole resource | no | yes | no | **yes** |
| PATCH | partial update | no | *usually* (depends) | no | **yes** |
| DELETE | remove | no | yes | no | sometimes |

```text
POST /users {name}         → 201 + Location: /users/7     (server picks the id)
PUT  /users/7 {full}       → 200/201                       (client picks the id — repeatable)
PATCH /users/7 {name}      → 200/204                       (diff only — must be idempotent by design)
DELETE /users/7            → 204                           (gone; repeats converge)
GET  /users/7              → 200 + representation          (see Content Negotiation)
```

- **POST vs PUT is about addressing:** POST to a *collection* (server assigns identity, non-idempotent); PUT to a *specific URL* (client asserts full state, repeatable). That one distinction prevents most duplicate-creation bugs.
- **PATCH idempotency is yours to guarantee:** `{"op":"set","name":"x"}` repeats safely; `{"op":"increment"}` doesn't — document which patches are replayable.
- **Method handling in Node:** raw `req.method` branching is manual (see [[HTTP Servers and the Request Lifecycle]]); frameworks route per method; CORS preflights are automatic `OPTIONS` — answer them, don't auth-block them.

## Semantics clients rely on

- **Caches** assume GET/HEAD replayable and POST not (see [[HTTP Caching]]) — a "GET that deletes" poisons prefetchers, crawlers, and browsers into firing it.
- **Proxies/redirects** preserve (307/308) or rewrite (301/302/303) methods — see [[HTTP Status Codes]]; API moves must use 307/308.
- **Retries** are licensed by idempotency — GET/PUT/DELETE auto-retry; bare POST never (see [[Idempotency]]).

---

## Practice (try before peeking)

1. A "cancel order" endpoint is `GET /orders/9/cancel` and email prefetchers keep cancelling orders. What broke, and what's the fix?
2. Client `PUT /avatars/me` retries after a timeout. Safe? What if it were bare `POST /avatars`?
3. A PATCH `{"balance": {"increment": 5}}` is retried. Idempotent? How would you make top-ups retry-safe?

<details><summary>Answers</summary>

1. GET must be safe (no side effects) — crawlers/prefetchers fire GETs freely. Fix: `POST /orders/9/cancel` (or DELETE the pending state) with auth + CSRF protection; GETs must never mutate.
2. PUT retries safely — full replacement converges (same bytes → same state). Bare POST retries risk double creation; add an `Idempotency-Key` or switch to PUT-with-client-id.
3. Not idempotent — each replay adds 5. Make it keyed (`POST` + `Idempotency-Key` per top-up intent) or absolute (`PUT {"balance": 120}` / PATCH-set), so repeats converge.

</details>

---

**Common traps:**
- GET/HEAD with side effects — the "prefetcher clicked delete" classic; mutating links are a vulnerability, not a shortcut
- POST for everything — surrenders cacheability, safe-retry, and meaningful status codes (201/204/409 stop working)
- PUT with partial bodies — PUT means *replace*; partial PUTs silently null missing fields — send PATCH for diffs
- Blocking `OPTIONS` with auth — CORS preflights carry no credentials by design; rejecting them breaks every browser client

---

**Takeaway:** The verb is the contract — pick it by guarantees (safe? repeatable? cacheable?), not by convenience.


**Up:** [[HTTP_Index]]
