---
artifact: test-spec
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  requirements.md: 673506edb49121f841d4582633faba52a07940e3
  plan.md: 9477bb6fa15cca8f5efabc9d0eeece9323071bfb
  adr-log.md: e4c81e48142236c3cfad1998d8c6fdf63bf1bf5a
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

# Test specification: Checkout and place order

## Summary
62 test cases: 40 unit, 15 integration, 7 end-to-end. Each REQ-01 to REQ-17 has one or more cases.
This run adds TC-57 to TC-62 for rework T-10 (F-01), ADR-06 and ADR-08.
Scenarios run as Cucumber.js features. Threat cases cover TH-01 to TH-11. Quality cases cover load, race and accessibility targets.

## Test cases
| ID | REQ | Scenario | Level | Expected result |
|---|---|---|---|---|
| TC-01 | REQ-01 | Review cart with 2 "Mug" | unit | View shows name, "9.50 EUR", quantity 2, line "19.00 EUR", total "19.00 EUR" |
| TC-02 | REQ-01 | Two lines with different products | unit | Each line has its own total. Cart total is the sum with 2 decimals |
| TC-03 | REQ-01 | Page renders the view | unit | `views.js` HTML shows all lines and the currency code |
| TC-04 | REQ-02 | Empty cart on view | unit | Result holds "Your cart is empty". No place action is offered |
| TC-05 | REQ-02 | Empty cart on place | unit | `place` with 0 lines creates no order and shows "Your cart is empty" |
| TC-06 | REQ-03 | Notice text | unit | The page view shows the exact notice above the delivery form |
| TC-07 | REQ-04 | Form fields | unit | Form has full name, street, city, postal code, country. Each has `required` |
| TC-08 | REQ-04 | Missing field on server | unit | `parseDelivery` gives an error for each missing field of the 5 |
| TC-09 | REQ-05 | Empty full name | unit | Error at full name |
| TC-10 | REQ-05 | City with 3 spaces | unit | Trim gives empty. Error at city |
| TC-11 | REQ-05 | Street with 101 characters | unit | Error at street |
| TC-12 | REQ-05 | Empty country | unit | Error at country |
| TC-13 | REQ-05 | Boundary 1 and 100 characters | unit | Both values pass for all 5 fields |
| TC-14 | REQ-05 | Invalid field on place | integration | 400, no order row, no stock change, other values returned in the answer |
| TC-15 | REQ-05 | Wrong type, extra field, body above 4 kB | integration | 400 or 413. No database call. No order |
| TC-16 | REQ-06 | Place valid order | integration | 1 order row. Lines hold name "Mug", unit 950, quantity 2. Total 1900. State "unpaid" |
| TC-17 | REQ-06 | Order keeps the price at placement | unit | After a price change, the stored order lines keep 9.50 EUR (BR-01) |
| TC-18 | REQ-06 | Client price and total ignored | integration | Order uses database price even if the body holds another price |
| TC-19 | REQ-06 | Two orders get two references | unit | References are different. `reference` and `checkout_token` are UNIQUE |
| TC-20 | REQ-07 | Reference format | unit | `newReference()` gives 22 base64url characters |
| TC-21 | REQ-07 | Reference from secure generator | unit | `crypto.randomBytes(16)` is called (spy). 1000 references have 0 duplicates |
| TC-22 | REQ-08 | Stock goes down | unit | Stock of "Mug" is 3 after an order of 2 |
| TC-23 | REQ-08 | Order and stock change together | unit | Insert fails after stock update. Rollback leaves stock 5 and 0 orders |
| TC-24 | REQ-09 | Quantity above stock | unit | Store stub gives stock 3 for quantity 4. Result "Only 3 available" for the line |
| TC-25 | REQ-09 | Quantity above stock, no change | unit | Result is a stock rejection. 0 orders. Stock stays 3 |
| TC-26 | REQ-09 | Quantity equal to stock | unit | Order accepted. Stock is 0 |
| TC-27 | REQ-09 | Two lines, one too large | unit | 0 orders. The stock of both products is unchanged |
| TC-28 | REQ-10 | Two orders for last item | integration | Stock 1. Two placements run at once. 1 order and 1 "Only 0 available" |
| TC-29 | REQ-10 | Stock never below 0 | unit | `CHECK (stock >= 0)` rejects a direct update to -1 |
| TC-30 | REQ-11 | Product removed | unit | Result "Product not available". No order |
| TC-31 | REQ-11 | Product removed on place | unit | Result is a "gone" rejection. 0 orders. Stock of other lines unchanged |
| TC-32 | REQ-12 | Price changed | unit | Total 10.00 EUR differs from seen 9.50 EUR. Result "Prices changed. Review your cart" with "10.00 EUR" |
| TC-33 | REQ-12 | Price changed on place | unit | Result is a price rejection. 0 orders. Stock unchanged |
| TC-34 | REQ-12 | Many problems in one cart | unit | Check order is gone product, then stock, then price |
| TC-35 | REQ-13 | Same token twice | unit | 1 order. Stock goes down by 1. Second answer holds the same reference |
| TC-36 | REQ-13 | Different tokens | unit | 2 orders for the same cart if stock allows |
| TC-37 | REQ-14 | Confirmation view | unit | Page shows the reference and "19.00 EUR" |
| TC-38 | REQ-14 | Cart cleared after success | e2e | Cart store has 0 lines after the order. Cart page shows empty |
| TC-39 | REQ-15 | Store fails during placement | integration | 503 "Order not placed. Try again". 0 orders. Stock 5 |
| TC-40 | REQ-15 | Cart kept after error | e2e | Cart still holds 2 "Mug". Form values stay |
| TC-41 | REQ-16 | Order 29 days old | unit | `deleteOlderThan` keeps the order |
| TC-42 | REQ-16 | Order 30 days old | unit | Order is deleted with its lines (cascade, foreign keys on) |
| TC-43 | REQ-16 | Order 31 days old | unit | Order is deleted with its lines |
| TC-44 | REQ-16 | Cleanup timer | unit | `startCleanup` runs at start, then each interval (fake timers). Timer does not block exit |
| TC-45 | REQ-16 | Cleanup keeps stock | unit | Stock is the same after deletion (BR-03) |
| TC-46 | REQ-16 | Backup copy | integration | The backup copy has 0 rows in `orders` and `order_lines` |
| TC-47 | REQ-17 | Checkout at 360 px | e2e | Guest completes checkout with no sign-in. No horizontal scroll |
| TC-48 | REQ-17 | Route needs no session | integration | `POST /checkout/orders` works with no cookie and no auth header |
| TC-49 | REQ-01 | Axe check of checkout page | e2e | 0 WCAG 2.2 AA errors on the page and the confirmation |
| TC-50 | REQ-04 | Field errors link to fields | e2e | Each error has `aria-describedby` at its field |
| TC-51 | REQ-10 | 100 competing placements (TH-04) | integration | 0 products with stock below 0 |
| TC-52 | REQ-06 | SQL text in field and cart (TH-01) | integration | Order stored as text. Tables intact |
| TC-53 | REQ-06 | Script in field and product name (TH-02) | integration | Output is escaped. CSP has `script-src 'self'` |
| TC-54 | REQ-06 | Headers and generic errors (TH-05, TH-06, TH-09, TH-10) | integration | `no-store` set. No details in logs. 503 shows no stack. Log holds ID and event |
| TC-55 | REQ-17 | Methods and CORS (TH-07, TH-11) | integration | Other methods give 405. Form content type gives 415. No CORS headers |
| TC-56 | REQ-10 | Rate limit and load (TH-08) | integration | Proxy limit covers `/checkout`. At 50 requests/s with 10,000 products, p95 is 500 ms or less |
| TC-57 | REQ-12 | Page script sends `seenTotal` (T-10, F-01) | unit | The `POST /checkout/orders` body holds `seenTotal`, the total of the last review |
| TC-58 | REQ-12 | Price changes between review and place (T-10, F-01) | e2e | Browser shows "Prices changed. Review your cart" and "10.00 EUR". 0 orders. Test fails before the T-10 fix |
| TC-59 | REQ-12 | Cart and form kept after price rejection (T-10) | e2e | Cart holds 1 "Mug". All 5 form values stay. The new total shows |
| TC-60 | REQ-16 | Config `CLEANUP_INTERVAL_MIN` (ADR-08) | unit | Default is 60. 1 and 1440 pass. 0 and 1441 give a config error |
| TC-61 | REQ-06 | Deploy on an old database file (ADR-06) | integration | `schema.sql` runs twice with no error. Old rows stay. `PRAGMA foreign_keys` is on |
| TC-62 | REQ-05 | Wrong type and extra field in delivery | unit | `parseDelivery` rejects a number, null, array or object value. One error for each field |

## Test data
- Catalog: "Mug" 9.50 EUR (950 minor units), stock 5. Source: fixture `test/fixtures/checkout.sql`.
- Second product "Plate" 4.00 EUR, stock 10, for multi-line carts.
- Valid delivery: made-up name, street, city, postal code and country of 1 to 100 characters.
- Invalid values: empty, 3 spaces, 100 characters (valid), 101 characters (invalid).
- Order ages: 29, 30 and 31 days. The test sets `created_at` and a fixed clock.
- Load data: 10,000 generated products. Source: generator script in T-09.
- Price change for TC-58: the test sets the price of "Mug" to 1000 minor units after the review. The test sets it through the database.
- Each test uses a new in-memory SQLite database. No real personal data.

## How to run
1. Run unit tests: `npm run test:unit`
2. Run integration tests: `npm run test:integration`
3. Run the scenarios: `npm run test:features`
4. Run browser and axe tests: `npm run test:e2e`
5. Run the T-10 regression test alone: `npm run test:e2e -- tests/features/checkout/browser.feature`
6. Run the load and race checks (T-09): `npm run test:load`

## Coverage
| REQ | Test cases |
|---|---|
| REQ-01 | TC-01, TC-02, TC-03, TC-49 |
| REQ-02 | TC-04, TC-05 |
| REQ-03 | TC-06 |
| REQ-04 | TC-07, TC-08, TC-50 |
| REQ-05 | TC-09, TC-10, TC-11, TC-12, TC-13, TC-14, TC-15, TC-62 |
| REQ-06 | TC-16, TC-17, TC-18, TC-19, TC-52, TC-53, TC-54, TC-61 |
| REQ-07 | TC-20, TC-21 |
| REQ-08 | TC-22, TC-23 |
| REQ-09 | TC-24, TC-25, TC-26, TC-27 |
| REQ-10 | TC-28, TC-29, TC-51, TC-56 |
| REQ-11 | TC-30, TC-31 |
| REQ-12 | TC-32, TC-33, TC-34, TC-57, TC-58, TC-59 |
| REQ-13 | TC-35, TC-36 |
| REQ-14 | TC-37, TC-38 |
| REQ-15 | TC-39, TC-40 |
| REQ-16 | TC-41, TC-42, TC-43, TC-44, TC-45, TC-46, TC-60 |
| REQ-17 | TC-47, TC-48, TC-55 |
