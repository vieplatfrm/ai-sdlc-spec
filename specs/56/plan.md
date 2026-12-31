---
artifact: plan
pbi: 56
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  requirements.md: 1291e5909a22fd8d46974f0d7bfc73eb78cd61c0
  project:architecture.md: d1141a6e9d1e9f026c2a8f4839b789c7378dbcbc
decisions: {}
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
optional_sections:
  - Rework
no_na:
  - Summary
  - Design
  - Tasks
  - Definition of Done
---

# Plan: Pay with test payment

The detailed design of this PBI and its tasks. It follows `project:architecture.md` (environments, hosting, configuration and secrets). It says only what differs from it.

## Summary
7 tasks (T-01..T-07) add a `payment` module to the existing app. One SQLite transaction sets the payment state once.
Critical path: T-01 → T-02 → T-03 → T-04 → T-05 → T-06 → T-07.

## Design
- Add the module `src/payment/` to the one app and the one SQLite file (architecture D-02, D-03). No new container, service or package. No external call (REQ-17).
- The page is `GET /pay/:reference`. The result is `POST /pay/:reference` with JSON. It follows the checkout pattern (JSON only, `no-store`, CSP, 405).
- The order is read with `readOrderByReference` of `src/orders/repository.js` (ADR-10). It has no delivery columns. The payment write has its own SQL.
- Pay is one `immediate` transaction. A new table `payments` has a UNIQUE payment token and a UNIQUE order. The state changes with `UPDATE ... WHERE payment_state = 'unpaid'` (ADR-07, REQ-10, REQ-11, REQ-14).
- The amount is `orders.total_minor`. The body amount is dropped (REQ-12, REQ-18). A failed result writes no row and keeps the order "unpaid" (REQ-07, REQ-08).
- Q3 default A: this PBI adds only a link on the order page and the confirmation page. It does not change the checkout flow.
- Differs from the architecture: one new table, no new config, no new container.

## Components and interfaces
| Component | Change | Interface |
|---|---|---|
| `src/payment/router.js` | new | `GET /pay/:reference` (page), `POST /pay/:reference` (body `{result, token}`). JSON only, 1 kB limit, `no-store`, `no-referrer`, CSP `script-src 'self'`. Other methods give 405 |
| `src/payment/service.js` | new | `viewPayment({reference})` and `pay({reference, result, token})`. Returns `{status, ...}`. No HTTP code |
| `src/payment/store.js` | new | `payOrder(db, {reference, token, now})` in one `immediate` transaction. Returns `paid`, `replay`, `already_paid`, `not_found` or `bad_token` |
| `src/payment/views.js` | new | HTML for the pay page, the result, "Order not found" and the errors. All output is escaped. Mobile CSS |
| `src/public/pay-page.mjs` | new | Makes the token when the page loads. Sends the 2 buttons with `fetch`. Shows the result on the same page. Keeps the token after an error |
| `src/orders/views.js`, `src/checkout/views.js` | change | A link "Pay this order" to `/pay/<reference>` when the order is unpaid (Q3: A) |
| `src/app.js`, `src/deploy/smoke.js` | change | Mount `/pay`. One read-only smoke check: a random valid reference gives 404 "Order not found" with no form |

![Components](diagrams/tl-components.svg)

## Data
`schema.sql` adds one table with `IF NOT EXISTS`, so a deploy on an old file keeps its data. Money is an integer in minor units.

| Table | Fields |
|---|---|
| `payments` | `id` INTEGER PK, `order_id` INTEGER NOT NULL UNIQUE, FK to `orders(id)` with `ON DELETE CASCADE`, `payment_token` TEXT NOT NULL UNIQUE, `amount_minor` INTEGER NOT NULL CHECK (>= 0), `created_at` INTEGER (epoch seconds) |

- `payments` holds successful payments only. UNIQUE `order_id` gives at most 1 successful payment for an order (REQ-11).
- `orders.payment_state` is not changed. The CHECK stays. This PBI writes only "unpaid" and "paid" (REQ-14). It never writes "failed".
- The cleanup of P-01 deletes the order, and the cascade deletes the payment. T-01 tests it (BR-06).
- The backup job removes `orders` rows. T-01 adds a test that `payments` rows leave the copy too.

## Behaviour
Open, `GET /pay/:reference`:
1. A reference with a wrong shape or no order gives 404 "Order not found" and no form (REQ-02).
2. A paid order gives the page with "Order is already paid" and no form (REQ-10). An unpaid order gives the page with lines, total, notice, 2 buttons (REQ-01, REQ-03, REQ-04, REQ-16).

Pay, `POST /pay/:reference`:
1. Check the JSON shape: `result` is "success" or "failure", `token` is 22 to 64 characters of `[A-Za-z0-9_-]`. Drop other fields, also `amount` (REQ-18). A bad shape gives 400.
2. Read the order. No order gives 404 (REQ-02).
3. "failure" on an unpaid order: write nothing. Return 200 "Payment failed. You can try again" (REQ-07, REQ-08).
4. "success": open one immediate transaction. If the order is paid and the token is the token of its payment, return the same success (replay, REQ-11). If it is paid with another token, return 409 "Order is already paid" (REQ-10).
5. If the token belongs to another order, return 400. Else insert the payment with `amount_minor = total_minor`. Run `UPDATE ... WHERE id = ? AND payment_state = 'unpaid'`. If 0 rows change, roll back and return 409. Commit (REQ-05, REQ-12, REQ-14).
6. Return 200 with the reference and the paid total (REQ-06). Stock is not read or written (REQ-09).

Error cases: any other exception rolls back, is logged with an internal ID and no personal data, and gives 503 "Payment not completed. Try again". The order stays "unpaid" (REQ-13, REQ-14). The page keeps its token, so a retry is safe. Status codes: 200, 400, 404, 405, 409, 415, 503.

## Threats
The payment form crosses the trust boundary at `POST /pay/:reference`. Controls follow the architecture threats.

| ID | Threat | STRIDE | Control | ASVS |
|---|---|---|---|---|
| TH-01 | SQL injection through the reference, token or result | Tampering | Bound parameters only. Check shape of all input before the database | v5.0.0-1.2.4 |
| TH-02 | Stored XSS from a product name in the page | Tampering | Escape all output. CSP `script-src 'self'` | v5.0.0-1.2.1 |
| TH-03 | A client sends another amount or state | Tampering | The server reads the total. It drops all body fields except `result` and `token` | v5.0.0-2.2.1 |
| TH-04 | A repeated or parallel submit pays twice | Tampering | UNIQUE token and order. One immediate transaction. `WHERE payment_state = 'unpaid'` | v5.0.0-2.3.1 |
| TH-05 | A person guesses a reference and pays or reads the order | Information disclosure | 128-bit reference (P-01). The page shows no delivery data | v5.0.0-11.5.1 |
| TH-06 | The pay page is cached or the reference leaks in a referrer | Information disclosure | `Cache-Control: no-store`, `Referrer-Policy: no-referrer` | v5.0.0-14.3.2 |
| TH-07 | A page on another site posts a payment for a victim | Tampering | JSON content type only. No CORS headers | v5.0.0-3.5.1 |
| TH-08 | Many requests overload the host | Denial of service | Proxy rate limit covers `/pay`. 1 kB body limit | v5.0.0-2.4.1 |
| TH-09 | A stack trace or SQL error in an answer | Information disclosure | The `errorHandler` and a generic 503 message | v5.0.0-16.5.1 |
| TH-10 | A client denies a payment | Repudiation | Log the payment event with a time and an internal ID | v5.0.0-16.2.5 |
| TH-11 | A write method on a read route | Elevation of privilege | Allow only GET and POST. Other methods give 405 | v5.0.0-8.2.1 |
| TH-12 | A viewer types a real card number | Information disclosure | No card field exists. The notice tells the viewer to enter no real data | v5.0.0-14.2.1 |

## Quality answers
| Characteristic | Target (from requirements) | How the design meets it |
|---|---|---|
| Functional suitability | 100% of scenarios pass. 0 "paid" orders with a wrong amount in 100 payments | Each REQ has a task and a test. The amount is `total_minor`. T-07 runs 100 payments and compares |
| Performance efficiency | p95 500 ms or less at 50 requests/s, 10,000 products | One indexed read and one short write. T-07 runs the load test |
| Compatibility | Latest 2 Chrome, Edge, Firefox, Safari. 360 px | Server HTML, one small ES module, the CSS of the order page |
| Interaction capability | 30 seconds or less. Result on the same page | 2 buttons. The script shows the result with no extra step. Axe check |
| Reliability | 99.0% each month. 0 partial payment states | One transaction. Rollback on any error. Test with a failing store |
| Security | ASVS L1. 0 card numbers. 1 payment for repeated submits | Threats TH-01 to TH-12. No card field. UNIQUE token and order |
| Maintainability | N/A: no extra target | Follows the layout of `checkout` and `orders` |
| Flexibility | N/A: no target | Not applicable |
| Safety | N/A: no physical harm risk | Not applicable |

## ADR requests
| Handoff | Decision needed | Why an ADR |
|---|---|---|
| H-01 | Payment record: table `payments` with UNIQUE token and UNIQUE order, success rows only, no new payment state | PBI 57 and later PBIs read the payment. A refund PBI changes the model |
| H-02 | Repeat rule: same token on a paid order gives the same success; another token gives "Order is already paid" | Extends ADR-07. Any later write route must use the same rule |

Handoffs are in `.harness/handoffs.json`. The harness numbers them in `handoffs.md`.

## Tasks
One task gives one PR. Each task lists the REQ tags it covers.

| ID | Task | REQ | Depends on | Size |
|---|---|---|---|---|
| T-01 | Payments data: table in `schema.sql`. Tests: old-schema file keeps data, cleanup cascade deletes the payment, backup copy has no `payments` rows | REQ-05, REQ-12, REQ-14 | none | S |
| T-02 | Store: `payOrder` in one immediate transaction with token replay, state guard, rollback. Tests: parallel submits, same token twice, failing store, stock unchanged, amount equals total | REQ-05, REQ-09, REQ-10, REQ-11, REQ-12, REQ-13, REQ-14 | T-01 | M |
| T-03 | Service: `viewPayment` and `pay` rules, result checks, drop of the amount, messages, 503 on error. Unit tests with a store stub | REQ-01, REQ-02, REQ-07, REQ-08, REQ-10, REQ-13, REQ-18 | T-02 | M |
| T-04 | Views and CSS: pay page with lines, notice, 2 buttons, no card field, result and error views, 360 px. Escape all output. Unit tests | REQ-01, REQ-02, REQ-03, REQ-04, REQ-06, REQ-10, REQ-15, REQ-16, REQ-17 | T-03 | M |
| T-05 | Route: `GET` and `POST /pay/:reference`, headers, 405, 415, body limit, mount in `app.js`. Cucumber features for all scenarios except the browser ones | REQ-02, REQ-04, REQ-06, REQ-07, REQ-10, REQ-11, REQ-13, REQ-18 | T-04 | M |
| T-06 | Page script `pay-page.mjs` (token, fetch, result on the page). Links from the order page and the confirmation page. Smoke check for an unknown reference | REQ-01, REQ-11, REQ-15 | T-05 | M |
| T-07 | Evidence: browser run of both paths at 360 px with axe, proxy rate limit test for `/pay`, 100 payments with amount check, load test at 50 requests/s with 10,000 products | REQ-05, REQ-15 | T-06 | S |

Size: S = 1 or 2 commits, M = 3 or 4 commits. Each commit has 300 changed lines or fewer and 10 files or fewer.

## Order
1. T-01
2. T-02
3. T-03
4. T-04
5. T-05
6. T-06
7. T-07

## Definition of Done
- [ ] Code and tests merged into `develop` through one PR.
- [ ] Every linked scenario passes. A scenario of a REQ in many tasks passes when the last of these tasks merges.
- [ ] Lint and analyzers pass.
- [ ] Commits follow Conventional Commits and have a `Refs:` footer.
- [ ] Each commit has 300 changed lines or fewer and 10 files or fewer.
- [ ] Each threat control of the task (TH-nn) has a test.
- [ ] `npm audit` shows 0 high or critical findings.
- [ ] Pages: the axe check shows 0 WCAG 2.2 AA errors (T-04, T-06).
- [ ] T-07: 0 "paid" orders with a wrong amount in 100 payments, and p95 500 ms or less.

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| The cleanup deletes an order while the shopper pays | Pay gives "Order not found" | Accepted. The store treats a gone order as 404 |
| The synchronous write blocks other requests at 50 requests/s | p95 above 500 ms | Short transaction, indexed reads. T-07 load test. Report to the SA |
| The proxy rate limit does not cover `/pay` | TH-08 control is missing | T-07 tests it and changes the `Caddyfile` if needed |
| Anyone with the reference can pay (BR-07) | A stranger pays an order | Accepted: no money moves. The reference has 128 bits |
| The token is lost after a page reload | A new token is made, and a paid order gives "Order is already paid" | Accepted. State stays correct |
| `payment_state` CHECK still allows "failed" | A later PBI could write it | ADR-10 fails closed on unknown state. This PBI writes only 2 values |
| The `orders` module changes while this PBI is built | Link or read breaks | T-06 has a test for the link. Only `readOrderByReference` is used |

## Open questions
None

