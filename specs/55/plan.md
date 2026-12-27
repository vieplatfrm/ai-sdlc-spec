---
artifact: plan
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  requirements.md: 673506edb49121f841d4582633faba52a07940e3
  project:architecture.md: d1141a6e9d1e9f026c2a8f4839b789c7378dbcbc
decisions:
  Q1: A (default)
  Q2: A (default)
template: plan
section_lines:
  Design: 40
  Components and interfaces: 30
  Data: 20
  Behaviour: 30
  Threats: 25
  Quality answers: 15
  ADR requests: 15
  Tasks: 40
  Order: 15
  Definition of Done: 12
  Risks: 15
  Open questions: 60
  Rework: 60
---

# Plan: Checkout and place order

The detailed design of this PBI and its tasks. It follows `project:architecture.md` (environments, hosting, configuration and secrets). It says only what differs from it.

## Summary
9 tasks (T-01..T-09) add a `checkout` module to the existing app. One SQLite transaction creates the order and reduces stock.
Critical path: T-01 → T-03 → T-04 → T-06 → T-07 → T-08 → T-09. T-02 and T-05 run in parallel.

## Design
- Add the module `src/checkout/` to the one app and the one SQLite file (architecture D-02). No new container, service or package.
- The cart stays in the browser. The browser sends the cart lines in the JSON body, like the cart routes. The server reads price and stock from the database and ignores client values (REQ-06, REQ-12).
- Place order is one `better-sqlite3` transaction: read products, check stock, reduce stock, insert order and lines (REQ-06, REQ-08 to REQ-11, REQ-15). One writer makes two competing orders safe (REQ-10).
- The checkout token is a random value that the browser makes when it opens the page. A unique index on the token gives at most 1 order (REQ-13).
- The order reference is `crypto.randomBytes(16)` in base64url, 128 bits (REQ-07).
- The cleanup runs in `app` at start and then each hour. The backup job already removes `orders` rows (REQ-16, architecture D-05).
- Differs from the architecture: it only adds tables, one config variable and one timer. The deploy files stay the same.

## Components and interfaces
| Component | Change | Interface |
|---|---|---|
| `src/checkout/router.js` | new | `GET /checkout` (page shell), `POST /checkout/view`, `POST /checkout/orders`. JSON only, 4 kB limit, `no-store`, CSP `script-src 'self'`. Other methods give 405 |
| `src/checkout/service.js` | new | `view({cart})` and `place({cart, delivery, token, seenTotal})`. Returns a result with a status. No HTTP code |
| `src/checkout/input.js` | new | `parseDelivery(body)`: trim, 1 to 100 characters, 5 fields, error for each field |
| `src/checkout/orders.js` | new | `placeOrder(db, data)` in one `immediate` transaction. `deleteOlderThan(db, cutoff)` |
| `src/checkout/reference.js` | new | `newReference()` gives 22 characters of base64url |
| `src/checkout/cleanup.js` | new | `startCleanup({db, intervalMs, logger})` runs once at start, then on a timer that does not block exit |
| `src/checkout/views.js` | new | HTML for the page, the form, errors and the confirmation. All output is escaped |
| `src/public/checkout-page.mjs` | new | Reads the cart store, sends the forms with `fetch`, clears the cart after success |
| `src/app.js`, `src/server.js`, `src/config.js` | change | Mount `/checkout`. Start the cleanup. Add `CLEANUP_INTERVAL_MIN` (default 60, 1 to 1440) |
| `src/deploy/smoke.js`, `src/public/cart-page.mjs` | change | One read-only smoke check for `/checkout`. A link from the cart page |

![Components](diagrams/tl-components.svg)

## Data
`schema.sql` adds two tables. They use `IF NOT EXISTS`, so a deploy on an old file keeps its data. Money is an integer in minor units (as `price_minor`).

| Table | Fields |
|---|---|
| `orders` | `id` INTEGER PK, `reference` TEXT UNIQUE, `checkout_token` TEXT UNIQUE, `created_at` INTEGER (epoch seconds), `total_minor` INTEGER, `currency` TEXT, `payment_state` TEXT default `unpaid` with CHECK, `full_name`, `street`, `city`, `postal_code`, `country` (TEXT, length 1 to 100) |
| `order_lines` | `order_id` FK with `ON DELETE CASCADE`, `product_id` INTEGER, `name` TEXT, `unit_minor` INTEGER, `quantity` INTEGER 1 or more |

- Index `orders_created_at` on `created_at` for the cleanup. `product_id` has no foreign key, so a product delete never blocks the cleanup.
- Cleanup: `DELETE FROM orders WHERE created_at <= :now - 30 days`. A 30-day-old order is deleted (REQ-16). Stock is not added back (BR-03).
- The backup job already deletes all `orders` rows from the copy. T-01 adds a test that `order_lines` leave the copy too.

## Behaviour
Place order, `POST /checkout/orders`:
1. Check the JSON shape and size, then the delivery fields. Any error gives 400 with the field errors and no database call (REQ-05).
2. Open one immediate transaction. If the token has an order, return that order (REQ-13).
3. Read the products of the cart lines. A missing product gives "Product not available" (REQ-11).
4. A quantity above stock gives "Only N available" for that line. N is the stock now, also 0 (REQ-09, REQ-10).
5. Compute the total from database prices. A total that differs from `seenTotal` gives "Prices changed. Review your cart" and the new total (REQ-12).
6. Reduce stock with `UPDATE ... WHERE stock >= ?`. Insert the order and lines. Commit (REQ-06, REQ-08).
7. Return the reference and total. The page script clears the cart store (REQ-14).

Error cases: any other exception rolls back, is logged with no personal data, and gives 503 "Order not placed. Try again". The cart stays (REQ-15). An empty cart gives "Your cart is empty" on view and on place (REQ-02). Check order for a cart with many problems: gone product, then stock, then price. Status codes: 200, 400, 409 (stock, price, gone), 503.

## Threats
Delivery details are personal data and cross the trust boundary at `POST /checkout/orders`. Controls follow the architecture threats.

| ID | Threat | STRIDE | Control | ASVS |
|---|---|---|---|---|
| TH-01 | SQL injection through a delivery field or the cart | Tampering | Bound parameters only. Check type, length and shape of all input | v5.0.0-1.2.4 |
| TH-02 | Stored XSS from a delivery detail or a product name in the page | Tampering | Escape all output. CSP `script-src 'self'` | v5.0.0-1.2.1 |
| TH-03 | A client sends a changed price, total or quantity | Tampering | The server reads prices and stock. `seenTotal` only triggers a recheck | v5.0.0-2.2.1 |
| TH-04 | A repeated submit orders twice or two orders take the last stock | Tampering | Unique token. One immediate transaction with `stock >= ?` | v5.0.0-2.3.1 |
| TH-05 | A person guesses a reference | Information disclosure | 128 random bits. No order read route in this PBI | v5.0.0-11.5.1 |
| TH-06 | Delivery details in logs or a cached page | Information disclosure | Log the internal ID and the event only. `Cache-Control: no-store` | v5.0.0-14.2.1 |
| TH-07 | A page on another site posts an order for a victim | Tampering | JSON content type only, which forces a CORS preflight. The server sends no CORS headers | v5.0.0-3.5.1 |
| TH-08 | Many orders drain stock or overload the host | Denial of service | Proxy rate limit covers `/checkout`. 4 kB body limit. Max cart lines as in the cart | v5.0.0-2.4.1 |
| TH-09 | A stack trace or SQL error in an answer | Information disclosure | The `errorHandler` and a generic 503 message | v5.0.0-16.5.1 |
| TH-10 | A client denies an order | Repudiation | Log the order event with a time and an internal ID | v5.0.0-16.2.5 |
| TH-11 | A write method on a read route | Elevation of privilege | Allow only the 3 routes. Other methods give 405 | v5.0.0-8.2.1 |

## Quality answers
| Characteristic | Target (from requirements) | How the design meets it |
|---|---|---|
| Functional suitability | 100% of scenarios pass. 0 orders with stock below 0 in 100 competing placements | Each REQ has a task and a test. The `CHECK (stock >= 0)` and `stock >= ?` guard. T-09 runs 100 competing placements |
| Performance efficiency | p95 500 ms or less at 50 requests/s, 10,000 products | Reads use the primary key. One short write transaction. T-09 runs the load test |
| Compatibility | Latest 2 Chrome, Edge, Firefox, Safari. 360 px | Server HTML and one small ES module. The same CSS as the cart |
| Interaction capability | 60 seconds or less. Error at the field | 5 fields on one page. Errors with `aria-describedby`. Values stay. Axe check |
| Reliability | 99.0% each month. 0 partial orders | One transaction. Rollback on any error. Test with a failing store |
| Security | ASVS L1. 128 bits. Server checks all input | Threats TH-01 to TH-11. `crypto.randomBytes(16)` |
| Maintainability | N/A: no extra target | Follows the cart module layout |
| Flexibility | N/A: no target | Not applicable |
| Safety | N/A: no physical harm risk | Not applicable |

## ADR requests
| Handoff | Decision needed | Why an ADR |
|---|---|---|
| H-01 | Order data model: tables `orders` and `order_lines`, integer minor units, epoch time, `payment_state` text | PBI 56 and 57 (P-02, P-03) read and change these tables |
| H-02 | Idempotency: client token with a unique index, or a server-issued token | Payment (P-02) must use the same pattern against double requests |
| H-03 | Order cleanup: in-process timer at start and hourly, or an external job | The cleanup runs in `app`. A second host or job runner changes it |

Handoffs are in `.harness/handoffs.json`. The harness numbers them in `handoffs.md`.

## Tasks
One task gives one PR. Each task lists the REQ tags it covers.

| ID | Task | REQ | Depends on | Size |
|---|---|---|---|---|
| T-01 | Orders data: two tables and index in `schema.sql`, `reference.js`, config `CLEANUP_INTERVAL_MIN`. Test the old-schema file and that `order_lines` leave the backup copy. Unit tests | REQ-06, REQ-07 | none | S |
| T-02 | Delivery input: `parseDelivery` with trim, limit of 100 and one error for each field. Unit tests | REQ-04, REQ-05 | none | S |
| T-03 | Order store: `placeOrder` in one transaction with stock guard, token reuse, rollback. Tests for competing orders and a failing store | REQ-06, REQ-08, REQ-09, REQ-10, REQ-11, REQ-13, REQ-15 | T-01 | M |
| T-04 | Checkout service: `view` and `place` rules, order of checks, messages, price recheck, with no HTTP code. Unit tests with a store stub | REQ-01, REQ-02, REQ-09, REQ-11, REQ-12, REQ-15 | T-02, T-03 | M |
| T-05 | Cleanup: `deleteOlderThan`, `startCleanup`, start from `server.js`. Tests for 29, 30 and 31 days | REQ-16 | T-01 | S |
| T-06 | Review page: views, `GET /checkout`, `POST /checkout/view`, mount in `app.js`. Notice, form, 360 px CSS, headers, 405. Features | REQ-01, REQ-02, REQ-03, REQ-04, REQ-17 | T-04 | M |
| T-07 | Place route: `POST /checkout/orders`, status codes, field errors, confirmation view, generic 503. Features | REQ-05, REQ-06, REQ-07, REQ-08, REQ-09, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15 | T-06 | M |
| T-08 | Page script `checkout-page.mjs`: read the store, make the token, send forms, keep values, clear the cart on success. Link from the cart page. Browser and axe tests | REQ-13, REQ-14, REQ-17 | T-07 | M |
| T-09 | Evidence: smoke check for `/checkout`, proxy rate limit test for `/checkout`, 100 competing placements, load test at 50 requests/s with 10,000 products | REQ-10, REQ-17 | T-05, T-08 | S |
| T-10 | Fix F-01: `checkout-page.mjs` sends `seenTotal`, the total of the last review, in the `POST /checkout/orders` body. On 409 "Prices changed" it shows the message and the new total, keeps the cart and the form values. Regression test: a browser scenario in `tests/features/checkout/browser.feature` that changes a price between review and place and expects "Prices changed. Review your cart". It fails before the fix. A unit test of the request body checks that `seenTotal` is present. Files: `src/public/checkout-page.mjs`, `src/checkout/views.js` (a total in the page, if missing), `tests/features/checkout/browser.feature`, `tests/unit/checkout-page.test.js` | REQ-12 | T-08 | S |

Size: S = 1 or 2 commits, M = 3 or 4 commits. Each commit has 300 changed lines or fewer and 10 files or fewer.

## Order
1. T-01 and T-02 in parallel
2. T-03 and T-05 in parallel (T-05 needs only T-01)
3. T-04
4. T-06
5. T-07
6. T-08
7. T-09
8. T-10 (rework round 1, needs only T-08; it can run before or after T-09)

## Definition of Done
- [ ] Code and tests merged into `develop` through one PR.
- [ ] Every linked scenario passes. A scenario of a REQ in many tasks passes when the last of these tasks merges.
- [ ] Lint and analyzers pass.
- [ ] Commits follow Conventional Commits and have a `Refs:` footer.
- [ ] Each commit has 300 changed lines or fewer and 10 files or fewer.
- [ ] Each threat control of the task (TH-nn) has a test.
- [ ] `npm audit` shows 0 high or critical findings.
- [ ] Pages: the axe check shows 0 WCAG 2.2 AA errors (T-06, T-08).
- [ ] T-09: 0 orders with stock below 0 in 100 competing placements, and p95 500 ms or less.
- [ ] T-10: the regression test fails before the fix and passes after it. The browser shows "Prices changed. Review your cart" when a price changes after the review.

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| The cart in the browser can hold old lines | Place order sees a gone product or low stock | REQ-09 and REQ-11 show the line error. The cart stays |
| The synchronous write blocks other requests at 50 requests/s | p95 above 500 ms | Short transaction, indexed reads. T-09 load test. Report the result to the SA |
| Unpaid orders hold stock until the cleanup (Q1, Q3 of requirements) | A demo catalog runs out of stock | Accepted by the defaults. Say so in the demo |
| The proxy rate limit does not cover `/checkout` | TH-08 control is missing | T-09 tests it and changes the `Caddyfile` if needed |
| Real personal data in a delivery field | Data stays up to 30 days | Notice, no logs of details, no orders in backups, cleanup |
| Hourly timer stops after a crash with no restart | Old orders stay | The app also runs the cleanup at start. Restart policy exists |
| Reviewer changes a default of requirements Q1 or Q3 | T-03 or T-05 change | The store hides the stock rule. The cleanup is one function |

## Open questions
None

## Rework
### Round 1 (demo cf70cee)
- F-01 (bug, REQ-12): fixed by T-10. Cause: the server checks `seenTotal`, but `checkout-page.mjs` never sends it (T-08 and T-07 tests used the service, not the browser path).
- Person action on the host (no task, not a finding): requirements and deployment Q1 default A applies. To set `CLEANUP_INTERVAL_MIN`, a person adds the name to the `app` environment in `src/deploy/compose.yaml`. Stock of product 3 is 0 on the demo host. Reset the demo data before the next demo.
