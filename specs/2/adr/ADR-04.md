---
artifact: adr-madr
pbi: 2
status: approved
harness_version: 1.10.1
template_version: 1.1.0
upstream:
  requirements.md: 13961b002b09084c6e454b9a159accf07d044786
decisions: {}
template: adr-madr
---

# ADR-04: Read the data source through a product source with a 3 s timeout, and fail closed

## Context and problem statement
When the data source gives no answer in 3 seconds, the cart rejects adds and changes (REQ-19) and shows no totals (REQ-20). The 3 s value must be configuration (Flexibility).
`better-sqlite3` is synchronous. A JavaScript timer cannot stop a call that blocks the event loop.

## Decision drivers
- REQ-19 and REQ-20 (requirements Q5: A): no wrong price and no excess quantity.
- 0 cart lines lost after a failed change (Reliability).
- A later remote data source must not change the cart service.

## Considered options
- A. A product source module with `async findMany(ids)`. It opens SQLite with `timeout: CART_SOURCE_TIMEOUT_MS`, so a locked database fails in time. A `Promise.race` timer covers a future remote source.
- B. Call the repository directly, with no timeout.
- C. Keep the last known prices and stock and use them on a failure (requirements Q5: B).

## Decision outcome
Chosen option: "A", because it meets REQ-19 and REQ-20 today and keeps the service the same for a remote source.
- On a timeout or a database error, a change returns 503 with "Cart not changed. Try again" and gives no `data-cart`, so `cart.js` does not write the store.
- Cart open returns 200 with "Prices and stock are not available", the lines without prices, and no totals.
- Removal (REQ-09, REQ-23) does not need the data source, so it works during a failure.

## Consequences
- Good: The store stays unchanged on every failure, so no cart line is lost.
- Good: The timeout is the config value `CART_SOURCE_TIMEOUT_MS`, default 3000.
- Bad: A slow SQLite query that does not wait for a lock still blocks the process. Indexed lookups of 50 IDs make this very unlikely.
