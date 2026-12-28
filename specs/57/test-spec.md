---
artifact: test-spec
pbi: 57
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  requirements.md: 5532b600bb98ef7ce76ffffa728d87099497c5fd
  plan.md: 975bbada11c5088eb24ddbfbbc811a4e4124446e
  adr-log.md: 8ae4340a80a6c69240b9aa4de3a085411515c5f7
decisions: {}
template: test-spec
section_lines:
  Test cases: 80
  Test data: 20
  How to run: 15
  Coverage: 30
no_na:
  - Summary
  - Test cases
  - Coverage
---

# Test specification: View an order

## Summary
47 test cases: 21 unit, 19 integration, 7 end-to-end. Each REQ-01 to REQ-11 has one or more cases.
Scenarios run as Cucumber.js features. Threat cases cover TH-01 to TH-10. Quality cases cover load, 360 px width and accessibility.

## Test cases
| ID | REQ | Scenario | Level | Expected result |
|---|---|---|---|---|
| TC-01 | REQ-01 | `viewOrder` with a reference of an existing order | unit | Result is `{status: 200, order}` |
| TC-02 | REQ-01 | Open "ORD-A" with no session or cookie | integration | HTTP 200. The page is the order page |
| TC-03 | REQ-01 | Confirmation page of P-01 links to the order | unit | `src/checkout/views.js` HTML has a link to `/orders/<reference>` |
| TC-04 | REQ-02 | Catalog price of "Mug" changed to 12.00 EUR after the order | integration | Page shows "Mug", "9.50 EUR", quantity 2, line total "19.00 EUR" |
| TC-05 | REQ-02 | Page shows the order reference | unit | `views.js` HTML holds the reference |
| TC-06 | REQ-02 | Order with 2 lines ("Mug", "Plate") | unit | Lines are in insert order. Each line has its own total |
| TC-07 | REQ-02 | `formatMinor(950, "EUR")` | unit | Result is "9.50 EUR" |
| TC-08 | REQ-02 | `formatMinor` for 0, 5, 100 and 99999999 minor units | unit | "0.00 EUR", "0.05 EUR", "1.00 EUR", "999999.99 EUR". No float error |
| TC-09 | REQ-02 | `formatMinor` with a currency that is not "EUR" | unit | Function throws |
| TC-10 | REQ-02 | Repository reads lines of "ORD-A" | integration | Lines have `name`, `unit_minor`, `quantity` only. Line total is `unit_minor * quantity` |
| TC-11 | REQ-03 | Open "ORD-A" | integration | Page shows the total "19.00 EUR" |
| TC-12 | REQ-03 | Total comes from the stored `total_minor` | unit | Stub has `total_minor` 1900. Page shows "19.00 EUR" |
| TC-13 | REQ-04 | Payment state "unpaid" | unit | Page shows "unpaid" |
| TC-14 | REQ-04 | Payment state "paid" | unit | Page shows "paid" |
| TC-15 | REQ-04 | Payment state "failed" | unit | Page shows "failed" |
| TC-16 | REQ-04 | Payment state "refunded" (outside the 3 states) | unit | Service gives 503. Page shows no state and no order data |
| TC-17 | REQ-04 | `PAYMENT_STATES` and the CHECK of ADR-06 (ADR-10) | integration | The constant and the CHECK list have the same 3 values |
| TC-18 | REQ-04 | Order page with state "unpaid", "paid", "failed" through the route | integration | HTTP 200 and the same state in the HTML for each state |
| TC-19 | REQ-05 | Open "ORD-A", change the state to "paid", open again | integration | Second page shows "paid" |
| TC-20 | REQ-05 | Two requests with the same reference | unit | Repository stub is called 2 times. No cache layer |
| TC-21 | REQ-06 | `isReference` with a valid 22-character base64url text | unit | Result is true |
| TC-22 | REQ-06 | `isReference` with "abc", "", 21 and 23 characters, 200 characters | unit | Result is false for each |
| TC-23 | REQ-06 | `isReference` with 22 characters that have "+", "/", "=", a space or a null byte | unit | Result is false for each |
| TC-24 | REQ-06 | Valid reference that no order has | integration | HTTP 404 and "Order not found" |
| TC-25 | REQ-06 | Malformed references: "abc" and 200 characters | integration | HTTP 404 and "Order not found". Repository stub has 0 calls |
| TC-26 | REQ-06 | Order deleted at 30 days (clock at 30 days and 1 second) | integration | HTTP 404 and "Order not found" |
| TC-27 | REQ-06 | Order at 29 days | integration | HTTP 200 |
| TC-28 | REQ-06 | Not-found page has a hint to check the reference | unit | HTML has 1 hint and no reference text |
| TC-29 | REQ-07 | Compare unknown valid reference and "abc" | integration | Same status, same headers (except `Date`) and same body bytes |
| TC-30 | REQ-07 | The 404 body does not hold the request reference | unit | Body for 2 different references is equal and has neither reference |
| TC-31 | REQ-08 | Order has street "1 Test Road" | integration | Page does not hold "1 Test Road", name, city, postal code or country |
| TC-32 | REQ-08 | Repository SQL text | unit | The query names no delivery column |
| TC-33 | REQ-09 | Open "ORD-A" 5 times | integration | Order row, lines, payment state and stock of "Mug" (3) are the same |
| TC-34 | REQ-09 | Repository source | unit | Repository holds only `SELECT` statements. Read transaction only |
| TC-35 | REQ-10 | Order page at 360 px, with a 100-character product name | e2e | `scrollWidth` is not more than `clientWidth`. No horizontal scroll |
| TC-36 | REQ-10 | Not-found page and 503 page at 360 px | e2e | No horizontal scroll |
| TC-37 | REQ-11 | Headers on a 200 response | integration | `X-Robots-Tag: noindex`, `Cache-Control: no-store` and `Referrer-Policy: no-referrer` |
| TC-38 | REQ-11 | Headers on 404, 405 and 503 responses | integration | The same 3 headers are on each response |
| TC-39 | REQ-01, REQ-06 | Smoke check with a random valid reference | integration | `smoke.js` sees 404, "Order not found" and the headers. It needs no order |
| TC-40 | REQ-11 | Header test for TH-06 on the HTTP server | e2e | Real server returns the headers for the 4 statuses |
| TC-41 | REQ-06 | TH-01: reference `' OR '1'='1` and `a'; DROP TABLE orders;--` | integration | 404. Tables are intact. The shape test stops the input before the query |
| TC-42 | REQ-02 | TH-02: product name `<script>alert(1)</script>` and `"><img src=x onerror=1>` | unit | HTML has escaped text. No `<script` tag from data |
| TC-43 | REQ-07 | TH-03, TH-04, TH-09: 1,000 random valid references at the app, then a proxy rate limit check on `/orders` | e2e | All 1,000 give the same 404 bytes. Proxy limit answers 429 above the set rate. 0 database calls for bad shapes |
| TC-44 | REQ-09 | TH-07, TH-08, TH-10: POST, PUT, PATCH and DELETE on the route. Open a reference. Force a database error. Read the app log and the response | integration | Write methods give 405 and the 3 headers. Order is unchanged. Log has no reference. 503 body has no stack trace |
| TC-45 | REQ-10 | Axe check (WCAG 2.2 AA) on the order page and the 404 page | e2e | 0 errors |
| TC-46 | REQ-05 | Load test: 50 requests/s for 60 s, 10,000 products and 1,000 orders | e2e | p95 500 ms or less. 0 server errors |
| TC-47 | REQ-07 | Proxy log format check | e2e | The Caddy log format does not hold the order path, or the check reports the finding for a person (ADR-09) |

## Test data
- Catalog: "Mug" 9.50 EUR (950 minor units), stock 3. Second product "Plate" 4.00 EUR. Source: fixture `test/fixtures/orders.sql`.
- Order "ORD-A": 2 "Mug", total 1900 minor units, state "unpaid". The test makes it through the P-01 repository or the fixture.
- Delivery for "ORD-A": made-up street "1 Test Road" and made-up name, city, postal code and country.
- Valid reference: 22 base64url characters from a seeded random generator. Invalid: "abc", empty, 21, 23 and 200 characters, and forbidden characters.
- Order ages: 29 days, 30 days and 30 days plus 1 second. The test sets `created_at` and a fixed clock.
- Unknown payment state: the test writes "refunded" with the CHECK off in a test database only.
- Product name with 100 characters and with script text for TC-35 and TC-42.
- Load data: 10,000 products and 1,000 orders from the generator script of PBI 55.
- Each test uses a new in-memory SQLite database. All data is made up. No real personal data (BR-03).

## How to run
1. Run unit tests: `npm run test:unit`
2. Run integration tests: `npm run test:integration`
3. Run the scenarios: `npm run test:features`
4. Run browser and axe tests: `npm run test:e2e`
5. Run the load check: `npm run test:load`
6. Run the dependency check: `npm audit --audit-level=high`

## Coverage
| REQ | Test cases |
|---|---|
| REQ-01 | TC-01, TC-02, TC-03, TC-39 |
| REQ-02 | TC-04, TC-05, TC-06, TC-07, TC-08, TC-09, TC-10, TC-42 |
| REQ-03 | TC-11, TC-12 |
| REQ-04 | TC-13, TC-14, TC-15, TC-16, TC-17, TC-18 |
| REQ-05 | TC-19, TC-20, TC-46 |
| REQ-06 | TC-21, TC-22, TC-23, TC-24, TC-25, TC-26, TC-27, TC-28, TC-39, TC-41 |
| REQ-07 | TC-29, TC-30, TC-43, TC-47 |
| REQ-08 | TC-31, TC-32 |
| REQ-09 | TC-33, TC-34, TC-44 |
| REQ-10 | TC-35, TC-36, TC-45 |
| REQ-11 | TC-37, TC-38, TC-40 |
