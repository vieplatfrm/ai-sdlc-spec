---
artifact: plan
pbi: 57
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  requirements.md: 5532b600bb98ef7ce76ffffa728d87099497c5fd
  project:architecture.md: d1141a6e9d1e9f026c2a8f4839b789c7378dbcbc
decisions:
  Q1: B (default)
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

# Plan: View an order

The detailed design of this PBI and its tasks. It follows `project:architecture.md` (environments, hosting, configuration and secrets). It says only what differs from it.

## Summary
7 tasks (T-01..T-07) add an `orders` module to the one app. The page only reads the tables that P-01 creates (ADR-06).
Critical path: T-01 → T-03 → T-04 → T-05 → T-06 → T-07. T-02 runs in parallel with T-01.

## Design
- Add the module `src/orders/` to the one app and the one SQLite file (architecture D-02). No new container, service, package, table or variable.
- The address is `GET /orders/<reference>` (requirements Q3: A). The reference has 22 base64url characters, as P-01 makes it (REQ-01, BR-01).
- A read of the order and its lines runs in one read transaction. A client sees the whole order or nothing (REQ-02 to REQ-05, REQ-09).
- Only the stored values are shown. The query selects named columns and never the delivery columns (REQ-08).
- The page is never cached. Each request reads the database (REQ-05, REQ-11).
- Unknown, malformed and deleted references take one code path with one fixed 404 body (REQ-06, REQ-07).
- Differs from the architecture: nothing. PBI 55 adds the tables and the 30-day cleanup. This PBI adds one read route.

## Components and interfaces
| Component | Change | Interface |
|---|---|---|
| `src/orders/router.js` | new | `GET /orders/:reference`. Sets the privacy headers on every response. Other methods give 405. Mounted in `src/app.js` |
| `src/orders/service.js` | new | `viewOrder({reference})` returns `{status: 200, order}`, `{status: 404}` or `{status: 503}`. No HTTP code |
| `src/orders/repository.js` | new | `readOrderByReference(db, reference)` returns the order with its lines, or `null`. One read transaction. Bound parameter |
| `src/orders/reference.js`, `src/orders/money.js` | new | `isReference(text)` tests the 22-character shape. `formatMinor(minor, currency)` gives "9.50 EUR" with integer math |
| `src/orders/views.js` | new | HTML for the order page, the not-found page and the error page. All output is escaped. Mobile CSS |
| `src/checkout/views.js` | change | The confirmation page links to `/orders/<reference>` |
| `src/deploy/smoke.js` | change | One read-only check: a valid random reference gives 404 "Order not found" with the headers |

![Components](diagrams/tl-components.svg)

## Data
N/A: no table, field or migration. The page reads the tables `orders` and `order_lines` of ADR-06.

- Read from `orders`: `reference`, `total_minor`, `currency`, `payment_state`. The query never names a delivery column.
- Read from `order_lines`: `name`, `unit_minor`, `quantity`, in insert order. The line total is `unit_minor * quantity`.
- The lookup uses the UNIQUE index of `reference`.
- A payment state outside "unpaid", "paid" and "failed" gives the 503 case. The page never shows an unknown value.

## Behaviour
Open an order, `GET /orders/<reference>`:
1. The router calls `viewOrder`. It never logs the reference.
2. `isReference` tests the shape. A wrong shape or length gives the 404 result, with no database call (REQ-06, REQ-07).
3. The repository reads the order and its lines in one read transaction (REQ-05, REQ-09).
4. No row gives the 404 result. A deleted order has no row (REQ-06, BR-02).
5. The service checks the payment state. The views format money from integers and escape names (REQ-02 to REQ-04).
6. The router sends 200 with the page and the headers `Cache-Control: no-store`, `X-Robots-Tag: noindex`, `Referrer-Policy: no-referrer` (REQ-11).

Error cases:
- 404: one fixed page "Order not found" with a hint to check the reference. The body does not contain the reference. All 404 responses have the same body (REQ-07).
- Database error or unknown payment state: the service gives 503. The page says "Order not shown. Try again" and shows no order data. The error is logged with no reference.
- Other methods on the route: 405 with the same headers.

## Threats
The route crosses the trust boundary from the browser to the app. The reference is the only key.

| ID | Threat | STRIDE | Control | ASVS |
|---|---|---|---|---|
| TH-01 | SQL injection through the reference | Tampering | Shape test first. Bound parameter only | v5.0.0-1.2.4 |
| TH-02 | Stored XSS from a product name in the page | Tampering | Escape all output. Test with `<script>` in a name | v5.0.0-1.2.1 |
| TH-03 | A person guesses a reference and reads an order | Information disclosure | 128-bit reference from P-01. A guess gives the same 404. Proxy rate limit | v5.0.0-11.5.1 |
| TH-04 | A person tells an unknown reference from a malformed one | Information disclosure | One code path and one fixed 404 body for both | v5.0.0-16.5.1 |
| TH-05 | Delivery details leak through the page | Information disclosure | Named columns in the query. A test with a delivery street | v5.0.0-14.2.1 |
| TH-06 | A cache or a search engine keeps the page. The reference leaks in a referrer | Information disclosure | `Cache-Control: no-store`, `X-Robots-Tag: noindex`, `Referrer-Policy: no-referrer` on every response | v5.0.0-14.3.2 |
| TH-07 | The reference stays in an app log | Information disclosure | The app logs no reference and no order data | v5.0.0-14.2.1 |
| TH-08 | A write method changes an order | Elevation of privilege | Only GET is allowed. Other methods give 405. The repository has only `SELECT` | v5.0.0-8.2.1 |
| TH-09 | Many guesses overload the host | Denial of service | Proxy rate limit covers `/orders`. A bad shape never reaches the database | v5.0.0-2.4.1 |
| TH-10 | A stack trace in an answer | Information disclosure | The `errorHandler` and the generic 503 page | v5.0.0-16.5.1 |

## Quality answers
| Characteristic | Target (from requirements) | How the design meets it |
|---|---|---|
| Functional suitability | 11 of 11 requirements pass. 0 wrong totals | Each REQ has a task and a test. The total comes from `total_minor`. Money uses integers |
| Performance efficiency | p95 500 ms or less at 50 requests/s with 10,000 products | One indexed read by `reference`. No write. T-07 runs the load test |
| Compatibility | Latest 2 versions of Chrome, Edge, Firefox, Safari | Server HTML and CSS only. No script is needed |
| Interaction capability | 360 px with no horizontal scroll. 1 next step on the 404 page | Responsive CSS. Long names wrap. T-07 runs a browser test at 360 px and an axe check |
| Reliability | 99.0% each month. A read error shows a retry message | One read transaction. Any error gives the 503 page and no partial order |
| Security | ASVS L1. 0 order data for a wrong reference. 0 difference between unknown and malformed | Threats TH-01 to TH-10. One fixed 404 body. A test compares the bytes |
| Maintainability | N/A: no new target | Follows the module layout of the cart and checkout |
| Flexibility | N/A: no target | Not applicable |
| Safety | N/A: no physical harm risk | Not applicable |

## ADR requests
| Handoff | Decision needed | Why an ADR |
|---|---|---|
| H-01 | Order page address and privacy policy: `GET /orders/<reference>`, no-store, noindex, no-referrer, one 404 body | P-01 links to it and P-02 may return to it. Changing the address breaks old links |
| H-02 | Shared order read: one `orders` repository for P-02 and P-03, and how the page treats an unknown payment state | P-02 sets the states and reads the same order. Two read paths can drift |

Handoffs are in `.harness/handoffs.json`. The harness numbers them in `handoffs.md`.

## Tasks
One task gives one PR. Each task lists the REQ tags it covers.

| ID | Task | REQ | Depends on | Size |
|---|---|---|---|---|
| T-01 | Helpers: `reference.js` (`isReference`, 22 base64url characters) and `money.js` (`formatMinor`, 2 decimals, currency code, integer math). Unit tests for good, short, long and odd characters | REQ-02, REQ-03, REQ-06, REQ-07 | none | S |
| T-02 | Order read: `repository.js` with named columns, one read transaction, bound parameter. Tests: stored price after a catalog change, a deleted order, no delivery column, row counts and stock the same after 5 reads | REQ-02, REQ-03, REQ-04, REQ-05, REQ-08, REQ-09 | none | S |
| T-03 | Service: `viewOrder` with the 200, 404 and 503 results. A bad shape skips the database. An unknown payment state gives 503. Unit tests with a repository stub | REQ-04, REQ-06, REQ-07, REQ-09 | T-01, T-02 | S |
| T-04 | Views and CSS: order page, one fixed not-found page, error page. Escape all output. Wrapping for 360 px. Unit tests, including `<script>` in a name | REQ-02, REQ-03, REQ-04, REQ-06, REQ-08, REQ-10 | T-03 | M |
| T-05 | Route: `GET /orders/:reference`, headers on every response, 405 for other methods, mount in `app.js`. Cucumber features for REQ-01 to REQ-09 and REQ-11. A byte test of the two 404 responses | REQ-01, REQ-05, REQ-06, REQ-07, REQ-09, REQ-11 | T-04 | M |
| T-06 | Link and smoke: the confirmation page of P-01 links to the order page. `smoke.js` checks a random valid reference for 404 "Order not found" and the headers | REQ-01, REQ-06 | T-05 | S |
| T-07 | Evidence: browser test and axe check at 360 px, proxy rate limit test for `/orders`, load test at 50 requests/s with 10,000 products and 1,000 orders, log check for no reference | REQ-10, REQ-07, REQ-11 | T-06 | S |

Size: S = 1 or 2 commits, M = 3 or 4 commits. Each commit has 300 changed lines or fewer and 10 files or fewer.

## Order
1. T-01 and T-02 in parallel
2. T-03
3. T-04
4. T-05
5. T-06
6. T-07

PBI 55 (P-01) must be merged and deployed before T-02. This PBI needs its tables.

Rework round 1 adds no task. F-01 is a new requirement and needs a person.

## Definition of Done
- [ ] Code and tests merged into `develop` through one PR.
- [ ] Every linked scenario passes. A scenario of a REQ in many tasks passes when the last of these tasks merges.
- [ ] Lint and analyzers pass.
- [ ] Commits follow Conventional Commits and have a `Refs:` footer.
- [ ] Each commit has 300 changed lines or fewer and 10 files or fewer.
- [ ] Each threat control of the task (TH-nn) has a test.
- [ ] `npm audit` shows 0 high or critical findings.
- [ ] The order page and the 404 page show 0 WCAG 2.2 AA errors in the axe check (T-04, T-07).
- [ ] T-07: p95 500 ms or less at 50 requests/s, and the page has no horizontal scroll at 360 px.

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| P-02 adds payment states that the page does not know | The page gives 503 for a valid order | ADR request H-02. T-03 has a test for each state. Update with the PBI 56 plan |
| The reference is in the URL, so the proxy access log keeps it | A person with host access can read references | The app never logs it. T-07 checks the proxy log format. A person sets the log at the host if needed |
| The shopper shares the page address | Another person sees the order | By design (BR-01). The page shows no delivery details (REQ-08) |
| The checkout confirmation view changes in PBI 55 rework | The link in T-06 conflicts | T-06 is small. Read the merged code before the change |
| Orders table has no rows in the demo | Smoke check shows only the 404 path | The scenarios create orders. The smoke check needs no order (architecture) |
| Money for a currency with another minor unit | Wrong decimals | The shop uses EUR only. `formatMinor` has a test for 2 decimals and throws for a currency it does not know |

## Open questions
### Q1. Who adds a requirement for whole words in the table header at 360 px (F-01)?
Why it matters: F-01 is a new need. No REQ covers it, so no task can fix it.

| Option | Result | Cost |
|---|---|---|
| A. Add a REQ to PBI 57 | One small CSS task in a next round | Reopens the requirements |
| B. Open a new PBI | PBI 57 closes. The need has an owner | A new PBI |
| C. Accept and close F-01 | No change | The header still wraps inside the word |

Default used: B
Why the default: The page is usable and the finding is minor. A new PBI keeps PBI 57 closed.
Reviewer action: choose A, B or C

## Rework

### Round 1 (demo 3d6e887)
- F-01: needs a person. The finding is of kind `requirement`. The header "Quantity" breaks inside the word at 360 px. No REQ asks that words stay whole. A person must add a new requirement, for example in PBI 57 or a new PBI. The page is still usable (severity minor). No task is planned here.
