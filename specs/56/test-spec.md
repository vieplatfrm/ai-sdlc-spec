---
artifact: test-spec
pbi: 56
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  requirements.md: 1291e5909a22fd8d46974f0d7bfc73eb78cd61c0
  plan.md: 1d38bf958d889392d0ac5a3d730b89d41697e1ad
  adr-log.md: 31210320fb3cfa47d7af42c72800e2c88882a710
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

# Test specification: Pay with test payment

## Summary
60 test cases: 18 unit, 35 integration, 7 end-to-end. Each REQ-01 to REQ-18 has one or more cases.
Scenarios run as Cucumber.js features. Threat cases cover TH-01 to TH-12. Quality cases cover load, 100 payments, rollback, axe and 360 px.

## Test cases
| ID | REQ | Scenario | Level | Expected result |
|---|---|---|---|---|
| TC-01 | REQ-01 | View of unpaid "ORD-A" | unit | View shows reference, "Mug", "9.50 EUR", quantity 2, line "19.00 EUR", total "19.00 EUR" |
| TC-02 | REQ-01 | Two lines with different products | unit | Each line has its own total. Order total is the sum with 2 decimals and the currency code |
| TC-03 | REQ-01 | Open the payment of an unpaid order | integration | `GET /pay/:reference` gives 200 and the page of TC-01 |
| TC-04 | REQ-01 | Links to payment (T-06, Q3: A) | integration | Order page and confirmation page show "Pay this order" to `/pay/<reference>` for an unpaid order only |
| TC-05 | REQ-02 | Reference that matches no order | unit | Result holds "Order not found". The view has no payment form |
| TC-06 | REQ-02 | Reference with a wrong shape (empty, 1 character, 200 characters, `../`) | unit | 404 "Order not found". No database read happens |
| TC-07 | REQ-02 | Order deleted by the cleanup (age 31 days) | integration | `GET` gives 404 "Order not found" and no form. The payment row is gone too |
| TC-08 | REQ-02 | Pay for an order that the cleanup deleted | integration | `POST` gives 404 "Order not found". No row is written |
| TC-09 | REQ-02 | Smoke check with a random valid reference | integration | `smoke.js` gets 404 "Order not found" with no form. The check writes nothing |
| TC-10 | REQ-03 | Notice text and position | unit | Page shows "Test payment. No money is taken. Do not enter real card data." before the 2 buttons |
| TC-11 | REQ-04 | Two simulated results | unit | Page has "Simulate success" and "Simulate failure" and no other payment choice |
| TC-12 | REQ-04 | Result value outside the list (`"maybe"`, empty, number, missing) | unit | Service returns 400. Order stays "unpaid". No row is written |
| TC-13 | REQ-17 | No card data fields | unit | Page has no input for card number, expiry date or security code |
| TC-14 | REQ-05 | Service success | unit | With a store stub that returns `paid`, the service returns status success |
| TC-15 | REQ-05 | Successful payment in the store | integration | `payOrder` sets "paid". One `payments` row has `amount_minor` 1900 |
| TC-16 | REQ-05 | Scenario: Successful payment | integration | Feature: state of "ORD-A" is "paid" and the paid amount is "19.00 EUR" |
| TC-17 | REQ-05 | One row for each paid order (ADR-11) | integration | After 20 payments, each "paid" order has exactly 1 `payments` row. Each "unpaid" order has 0 |
| TC-18 | REQ-06 | Success view | unit | View shows "Payment successful", the reference and "19.00 EUR" |
| TC-19 | REQ-06 | Scenario: Success message | integration | `POST` with "success" gives 200. Body holds the message, the reference and the paid total |
| TC-20 | REQ-07 | Failure in the service | unit | Service returns "Payment failed. You can try again". The store stub gets no write call |
| TC-21 | REQ-07 | Scenario: Failed payment | integration | `POST` with "failure" gives 200. State of "ORD-A" is "unpaid". No `payments` row exists |
| TC-22 | REQ-08 | Try again after 3 failures | integration | After 3 failures, "success" sets the state to "paid" |
| TC-23 | REQ-08 | Failure after failure with the same token | integration | Each failure gives 200 with the same message. The order stays "unpaid" |
| TC-24 | REQ-09 | Stock after success (stock 3) | integration | Stock of "Mug" is 3 after "Simulate success" |
| TC-25 | REQ-09 | Stock after failure (stock 3) | integration | Stock of "Mug" is 3 after "Simulate failure" |
| TC-26 | REQ-10 | Paid order page | unit | View shows "Order is already paid" and no payment form |
| TC-27 | REQ-10 | Scenario: Pay a paid order | integration | `POST` with a new token gives 409 "Order is already paid". State and `payments` row are unchanged |
| TC-28 | REQ-10 | Other token on a paid order (ADR-07) | integration | Status 409. The amount and the first token stay as they were |
| TC-29 | REQ-11 | Same token twice | integration | 1st gives 200. 2nd gives the same 200 success (replay). 1 `payments` row exists |
| TC-30 | REQ-11 | Two submits at the same time | integration | 2 parallel calls with different tokens. 1 gives 200 and 1 gives 409. 1 `payments` row exists |
| TC-31 | REQ-11 | Token of another order (ADR-07) | integration | Status 400. No write happens. Both orders keep their state |
| TC-32 | REQ-11 | Token length 21, 22, 64 and 65 characters, and a bad character | unit | 21, 65 and the bad character give 400. 22 and 64 are valid |
| TC-33 | REQ-11 | Double click on the button in a browser | e2e | The page sends the same token. The order has 1 payment. The page shows 1 result |
| TC-34 | REQ-12 | Amount in the store | unit | `payOrder` uses `orders.total_minor` for `amount_minor` for 3 totals: 1, 1900 and 99999999 |
| TC-35 | REQ-12 | 100 payments with an amount check | integration | In 100 payments, 0 "paid" orders have an amount that differs from the order total |
| TC-36 | REQ-18 | Amount field in the body | unit | The service drops `amount`. The store stub gets only `reference`, `result` and `token` |
| TC-37 | REQ-18 | Scenario: Browser sends a wrong amount | integration | `POST` with `amount` "1.00 EUR" (100 minor) gives a paid amount of "19.00 EUR" |
| TC-38 | REQ-18 | Extra fields `state` "paid" and `order_id` (TH-03) | integration | Order stays "unpaid" after a "failure" with these fields. Fields have no effect |
| TC-39 | REQ-13 | Data store fails during payment | integration | The store stub throws. Status 503 "Payment not completed. Try again". State is "unpaid" |
| TC-40 | REQ-13 | Error text (TH-09) | unit | 503 body holds no stack trace, no SQL text and no file path. The log holds an internal ID |
| TC-41 | REQ-13 | Retry after 503 with the same token | integration | The retry gives 200 success. 1 `payments` row exists |
| TC-42 | REQ-14 | Failure after the insert | integration | The `UPDATE` throws. The transaction rolls back. 0 `payments` rows and state "unpaid" |
| TC-43 | REQ-14 | State guard changes 0 rows | integration | An order set to "paid" between read and write gives 409. The insert rolls back |
| TC-44 | REQ-14 | State values after 200 mixed calls | integration | After success, failure, replay and error calls, each order is "unpaid" or "paid". No other value exists |
| TC-45 | REQ-14 | Old-schema file (T-01) | integration | `schema.sql` on an old file adds `payments` and keeps all order rows |
| TC-46 | REQ-14 | Cleanup cascade (BR-06) | integration | The cleanup deletes a paid order. Its `payments` row is gone too |
| TC-47 | REQ-05 | Backup copy (T-01) | integration | The backup copy has no `payments` rows |
| TC-48 | REQ-15 | Both paths at 360 px, no sign-in | e2e | Success path and failure path finish with no sign-in and no horizontal scroll |
| TC-49 | REQ-15 | Axe check on pay page, result and error | e2e | 0 WCAG 2.2 AA errors |
| TC-50 | REQ-15 | Latest 2 Chrome, Edge, Firefox, Safari | e2e | Both paths work in each browser |
| TC-51 | REQ-15 | Time to pay (30 seconds or less) | e2e | From page load to the result message, a scripted viewer needs 30 seconds or less. The result shows with no extra step |
| TC-52 | REQ-16 | Notice for made-up data | unit | Page shows "Enter made-up data only. ShopLite deletes orders after 30 days." |
| TC-53 | REQ-01 | Product name `<script>` and `"` (TH-02) | unit | Output has escaped text. No script element runs |
| TC-54 | REQ-01 | Headers and no delivery data (TH-05, TH-06) | integration | `Cache-Control: no-store`, `Referrer-Policy: no-referrer`, CSP `script-src 'self'`. Body has no delivery field |
| TC-55 | REQ-02 | SQL text in reference, token and result (TH-01) | integration | Inputs such as `' OR 1=1 --` give 400 or 404. The tables hold the same rows afterward |
| TC-56 | REQ-18 | Content type and CORS (TH-07) | integration | `text/plain` and form types give 415. No CORS headers in any answer |
| TC-57 | REQ-18 | Methods and body size (TH-08, TH-11) | integration | PUT, PATCH and DELETE give 405. A body over 1 kB is rejected. No row is written |
| TC-58 | REQ-05 | Log of the payment event (TH-10) | integration | A successful payment writes 1 log line with a time and an internal ID. The line has no personal data |
| TC-59 | REQ-11 | Proxy rate limit for `/pay` (TH-08) | e2e | A burst above the limit gets 429 from the proxy. A normal request passes |
| TC-60 | REQ-05 | Load test | e2e | At 50 requests/s with 10,000 products, p95 of submit payment is 500 ms or less |

## Test data
- Catalog: "Mug" 9.50 EUR (950 minor units), stock 3. Source: fixture `test/fixtures/payment.sql`, built on the checkout fixture.
- Orders: "ORD-A" has 2 "Mug", total 1900 minor units, state "unpaid". A second order "ORD-B" is for TC-31. A "paid" order is for TC-26 to TC-28.
- Second product "Plate" 4.00 EUR for TC-02.
- Tokens: valid tokens of 22 and 64 characters. Invalid tokens of 21 and 65 characters, and one with a space.
- Bad references: empty, 1 character, 200 characters, `../` and `' OR 1=1 --`.
- Order ages: 29, 30 and 31 days. The test sets `created_at` and a fixed clock.
- Failing store: a stub or a trigger that throws at the insert or at the update (TC-39, TC-42).
- Load data: 10,000 generated products. Source: generator script of the checkout tests.
- Each test uses a new in-memory SQLite database. All data is made up.

## How to run
1. Run unit tests: `npm run test:unit`
2. Run integration tests: `npm run test:integration`
3. Run the scenarios: `npm run test:features`
4. Run browser and axe tests: `npm run test:e2e`
5. Run the load and rate limit checks (T-07): `npm run test:load`

## Coverage
| REQ | Test cases |
|---|---|
| REQ-01 | TC-01, TC-02, TC-03, TC-04, TC-53, TC-54 |
| REQ-02 | TC-05, TC-06, TC-07, TC-08, TC-09, TC-55 |
| REQ-03 | TC-10 |
| REQ-04 | TC-11, TC-12 |
| REQ-05 | TC-14, TC-15, TC-16, TC-17, TC-47, TC-58, TC-60 |
| REQ-06 | TC-18, TC-19 |
| REQ-07 | TC-20, TC-21 |
| REQ-08 | TC-22, TC-23 |
| REQ-09 | TC-24, TC-25 |
| REQ-10 | TC-26, TC-27, TC-28 |
| REQ-11 | TC-29, TC-30, TC-31, TC-32, TC-33, TC-59 |
| REQ-12 | TC-34, TC-35 |
| REQ-13 | TC-39, TC-40, TC-41 |
| REQ-14 | TC-42, TC-43, TC-44, TC-45, TC-46 |
| REQ-15 | TC-48, TC-49, TC-50, TC-51 |
| REQ-16 | TC-52 |
| REQ-17 | TC-13 |
| REQ-18 | TC-36, TC-37, TC-38, TC-56, TC-57 |
