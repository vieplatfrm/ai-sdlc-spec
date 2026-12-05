---
artifact: test-spec
pbi: 2
status: approved
harness_version: 1.10.1
template_version: 1.1.0
upstream:
  requirements.md: 13961b002b09084c6e454b9a159accf07d044786
  solution.md: 5fa5588c45a0d073e115ce7a7593e71dfa6da2f2
  plan.md: affdc8fe73370ebc4c67bdf07cf0697c98d6d40a
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: A (default)
  Q4: A (default)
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

# Test specification: Shopping cart

## Summary
72 test cases: 43 unit (TC-01..TC-43), 18 integration (TC-44..TC-61) and 11 end-to-end (TC-62..TC-72).
They cover REQ-01..REQ-23, TH-01..TH-09 and each testable quality target. 99.5% monthly availability needs production monitoring.
4 open questions use default A.

## Test cases
Unit = codec, input check, service, source, config, views or browser store in Node. Integration = Cucumber + supertest on `createApp(deps)`. End-to-end = real process, browser or load tool.

| ID | REQ | Scenario | Level | Expected result |
|---|---|---|---|---|
| TC-01 | REQ-01 | Add "Mug" to an empty cart: no quantity, empty field (Q3), 3, stock 5 | unit | Quantity 1, 1, 3, 5 |
| TC-02 | REQ-01 | Add an unknown product ID | unit | 404 "Product not found". No new cart |
| TC-03 | REQ-02 | Add 1 "Mug" to 2 "Mug". Add an existing product to a 50-line cart | unit | 1 line with the sum. No "Cart is full" |
| TC-04 | REQ-03 | Service and view output for 3 "Mug" | unit | Name, "9.50 EUR", 3, "28.50 EUR". Shown fields only |
| TC-05 | REQ-04 | Store writes a cart, then a new store instance reads the same storage | unit | Same lines. Key `shoplite.cart`, `v` 1, IDs and quantities only |
| TC-06 | REQ-05 | Store and codec: age 30 days minus 1 s, 30 days, 31 days (Q1) | unit | Kept, empty, empty. The store clears an old cart |
| TC-07 | REQ-05 | Success answer after each change type | unit | `changed` is the server time. A view does not move `changed` |
| TC-08 | REQ-06 | Add a new product to carts with 49 and 50 lines | unit | 49: 50 lines. 50: 409 "Cart is full" |
| TC-09 | REQ-06 | `CART_MAX_LINES`, `CART_TTL_DAYS`, `CART_SOURCE_TIMEOUT_MS`: defaults, changed values, 0, -1, "abc" | unit | Defaults 50, 30, 3000. Changed values apply. Bad values stop the start |
| TC-10 | REQ-07 | Set 2 "Mug" to 1, 5, "005" | unit | Quantity 1, 5, 5 |
| TC-11 | REQ-08 | Set quantity to "-1", "1.5", "abc", "", " 2", "+1", "1e2" | unit | 400 "Enter a whole number of 1 or more". No new cart |
| TC-12 | REQ-08 | Add with "0" and "00". Set "0" for a product that is not in the cart | unit | Same message. No new cart |
| TC-13 | REQ-09 | Remove 1 of 2 lines. Remove an ID that is not in the cart | unit | Only the other line stays. Second case: cart unchanged, no error |
| TC-14 | REQ-10 | Service with 0 lines | unit | "Your cart is empty", "0.00 EUR" |
| TC-15 | REQ-11 | Total of 2 "Mug" + 1 "Pan". All lines unavailable | unit | "39.00 EUR". "0.00 EUR" |
| TC-16 | REQ-11 | Total with a flagged line: 4 "Mug", stock 0 (BR-04) | unit | "38.00 EUR" |
| TC-17 | REQ-12 | Format 0, 5, 950, 99999999 minor units, and 50 lines of 0.10 | unit | 2 decimals and "EUR". Sum is exact "5.00 EUR" |
| TC-18 | REQ-13 | Change the stub price and stock between 2 service calls | unit | Second call uses new values. 1 source call for each request |
| TC-19 | REQ-13 | `findStock` with 1 and 50 IDs on `:memory:` | unit | id, name, price, currency, stock. Missing IDs are not returned |
| TC-20 | REQ-13 | `open.js` on an old-schema file, then open it again. Insert stock -1 | unit | `stock` column added with 0, data kept. -1 is rejected |
| TC-21 | REQ-14 | 4 "Mug", stock 5: add 1, add 2, set 5, set 6, set 20 digits | unit | 1 and 5 pass. Others: 409. No new cart |
| TC-22 | REQ-14 | Add a product with stock 0. Lower a flagged line to a value above stock | unit | 409. No new cart |
| TC-23 | REQ-15 | Message for stock 5 and stock 0 | unit | "Only 5 available", "Only 0 available" |
| TC-24 | REQ-16 | Line quantity equal to stock, 1 above stock, stock 0 | unit | No flag. Flag with stock. Flag with 0 |
| TC-25 | REQ-16 | Change another line while "Mug" is flagged | unit | Change passes. "Mug" keeps its flag |
| TC-26 | REQ-17 | View and codec output of a flagged line. Then set it within stock | unit | Quantity kept in `data-cart`. Flag goes away after the set |
| TC-27 | REQ-18 | Source does not return "Mug" | unit | "Product not available", line kept, not in the total |
| TC-28 | REQ-19 | Source stub answers at 2999 ms and gives no answer at 3000 ms (fake clock) | unit | First passes. Second: 503 "Cart not changed. Try again" |
| TC-29 | REQ-19 | Source throws a database error on add and set (TH-06) | unit | Same 503 message. No new cart |
| TC-30 | REQ-19 | `CART_SOURCE_TIMEOUT_MS` 100 with a locked database file | unit | Source fails in less than 1 s |
| TC-31 | REQ-20 | Service view when the source fails | unit | "Prices and stock are not available". No prices, no totals |
| TC-32 | REQ-21 | Another writer changes the storage between 2 store reads | unit | The second read has the latest cart. No copy in memory |
| TC-33 | REQ-21 | Store reads broken JSON, wrong `v`, no key | unit | Empty cart. No exception |
| TC-34 | REQ-22 | View of `<main>` after a change | unit | Lines, total, `data-cart`, `role="status"` message |
| TC-35 | REQ-23 | Set "0" for an existing line, with the source up and down | unit | Line removed. No source call is necessary |
| TC-36 | REQ-09 | Remove a line while the source is down | unit | Line removed. New cart in the answer |
| TC-37 | REQ-01 | Codec: bad shape, ID or quantity 0, -1, 1.5, "1", above safe integer, duplicate ID (TH-01) | unit | Empty cart. Source gets no bad value |
| TC-38 | REQ-06 | Codec: 50 and 51 lines. Limit set to 10 with 11 lines (TH-01, Q4) | unit | 50 accepted. 51 and 11: empty cart |
| TC-39 | REQ-11 | Body with extra price, total and stock fields (TH-02) | unit | Never used. Totals use source values |
| TC-40 | REQ-03 | Product name `<script>` and quotes in cart view and add form (TH-04) | unit | All values escaped |
| TC-41 | REQ-12 | Error handler gets stack and SQL text from a cart route (TH-08) | unit | Fixed message. No stack, no SQL. Details logged |
| TC-42 | REQ-14 | Cart modules use a repository spy for add, set, remove, view (TH-09) | unit | Only read queries. No write |
| TC-43 | REQ-08 | Cart views and add form markup | unit | Labelled quantity inputs, `<noscript>` message |
| TC-44 | REQ-01 | `@REQ-01` add outline through `POST /cart/lines` | integration | 200. `data-cart` has quantity 1 or 3 |
| TC-45 | REQ-02 | `@REQ-02 @REQ-03` add a product that is in the cart | integration | 1 line, "9.50 EUR", 3, "28.50 EUR" |
| TC-46 | REQ-06 | `@REQ-06` cart is full | integration | 409 "Cart is full". No `data-cart` |
| TC-47 | REQ-08 | `@REQ-08` invalid quantity outline and add with 0 | integration | 400 with the message. No `data-cart` |
| TC-48 | REQ-23 | `@REQ-23` set "Mug" to 0 | integration | Only "Pan" |
| TC-49 | REQ-10 | `@REQ-09 @REQ-10` remove the last product | integration | "Your cart is empty", "0.00 EUR" |
| TC-50 | REQ-11 | `@REQ-11 @REQ-12 @REQ-13` price change | integration | "40.00 EUR" |
| TC-51 | REQ-14 | `@REQ-14 @REQ-15` stock outline | integration | 409 "Only 5 available". No `data-cart` |
| TC-52 | REQ-16 | `@REQ-16 @REQ-17` stock falls to 0 | integration | Flag, quantity 4, available 0 |
| TC-53 | REQ-18 | `@REQ-11 @REQ-18` product no longer exists | integration | Line message. Total "20.00 EUR" |
| TC-54 | REQ-19 | `@REQ-19` source fails during a change | integration | 503 with the message. No `data-cart` |
| TC-55 | REQ-20 | `@REQ-20` source fails on `/cart/view` | integration | 200 with the message. No totals |
| TC-56 | REQ-05 | `@REQ-05` post a cart with `changed` 30 days ago | integration | Empty cart |
| TC-57 | REQ-01 | POST routes with form content type, 4096 and 4097 byte bodies, bad JSON (TH-01) | integration | 4096 accepted. Others: 4xx, no `data-cart`, no stack |
| TC-58 | REQ-03 | Headers of `GET /cart`, all POST answers and rejects (TH-07) | integration | `Cache-Control: no-store` |
| TC-59 | REQ-03 | CSP on cart pages and product page (TH-03) | integration | `script-src 'self'`. No third-party or inline script |
| TC-60 | REQ-04 | Cart requests and answers with no cookie and no sign-in | integration | 200. No `Set-Cookie` |
| TC-61 | REQ-07 | Operator writes stock from a second connection, then set quantity | integration | New stock applies on the next request |
| TC-62 | REQ-04 | `@REQ-04` restart the browser with the same profile, and reload | e2e | 2 "Mug" after each |
| TC-63 | REQ-05 | `@REQ-05` stored cart 30 days old, Chromium, Firefox, Edge | e2e | Empty cart. Store cleared |
| TC-64 | REQ-22 | `@REQ-07 @REQ-22` set quantity 5 | e2e | 5, "47.50 EUR". No page load. Focus on the message |
| TC-65 | REQ-21 | `@REQ-21` 2 tabs add "Mug" then "Pan" | e2e | Both lines in the store and in both tabs |
| TC-66 | REQ-01 | Add from the product page: success, then a stock reject | e2e | Success opens `/cart`. Reject stays with the message, store same |
| TC-67 | REQ-19 | Rejects, 503, network loss and a tampered store in the browser | e2e | Reject: store same, 0 lines lost. Tampered: store cleared (TH-01) |
| TC-68 | REQ-12 | axe on cart (full, empty, flagged, error) and product page at 360 and 1280 px | e2e | 0 WCAG 2.2 AA errors. No horizontal scroll at 360 px |
| TC-69 | REQ-22 | Smoke: add, change, remove on 4 browser engines. Hostile name in the swap (TH-04) | e2e | All work. No script runs |
| TC-70 | REQ-13 | Load: 50 requests/s, 50-line view and changes, 5 min. Browser timing (Q2) | e2e | p95 1 s or less. 0 errors |
| TC-71 | REQ-01 | Caddy: POST cart routes above the rate limit from 1 IP (TH-05) | e2e | 429. Other IPs get 200 |
| TC-72 | REQ-01 | OWASP ZAP scan and `npm audit` | e2e | 0 high or critical findings |

## Test data
| Data set | Content | Source |
|---|---|---|
| Base | "Mug" 950 EUR minor, stock 5. "Pan" 2000 EUR minor, stock 10 | `Given` steps, SQLite `:memory:` |
| Full cart | 50 products with stock, plus "Mug" outside the cart | Test helper |
| Hostile | Names with `<script>`, quotes and `&`. Bad bodies of TC-37 and TC-39 | Test code |
| Old schema | PBI #1 `products` table with no `stock` column, in a temporary file | Test helper |
| Source failure | Stub that gives no answer or throws. Injected through `createApp(deps)` | Test code |
| Load | `db/seed.js --count 10000` with stock values. Bodies with 50 lines | Seed job |

- Inject a fake clock for the cart age and the timeout. TC-30 alone waits in real time.
- Make all data in test code. Use no production data.

## How to run
1. Run `npm ci` with Node 22.
2. Run unit tests: `npm run test:unit`.
3. Run integration tests: `npx cucumber-js tests/features/cart`.
4. Run one REQ: `npx cucumber-js --tags @REQ-14`.
5. Measure coverage: `npx c8 --check-coverage --lines 80 --include "src/cart/**" --include "src/public/cart.js" npm test`.
6. Run browser tests (TC-62..TC-69): `npx playwright test`. Check real Safari by hand before release.
7. Run the load test (TC-70) directly on the app port, without the proxy rate limit: `k6 run tests/load/cart.js`.
8. Run the proxy test (TC-71): `npm run test:proxy`.
9. Run the scan (TC-72): `npm audit --audit-level=high` and the ZAP baseline scan.
10. CI runs steps 2 to 6 on each PR. Run steps 7 to 9 before a release.

## Coverage
| REQ | Test cases |
|---|---|
| REQ-01 | TC-01, TC-02, TC-37, TC-44, TC-57, TC-66, TC-71, TC-72 |
| REQ-02 | TC-03, TC-45 |
| REQ-03 | TC-04, TC-40, TC-45, TC-58, TC-59 |
| REQ-04 | TC-05, TC-60, TC-62 |
| REQ-05 | TC-06, TC-07, TC-56, TC-63 |
| REQ-06 | TC-08, TC-09, TC-38, TC-46 |
| REQ-07 | TC-10, TC-61, TC-64 |
| REQ-08 | TC-11, TC-12, TC-43, TC-47 |
| REQ-09 | TC-13, TC-36, TC-49 |
| REQ-10 | TC-14, TC-49 |
| REQ-11 | TC-15, TC-16, TC-39, TC-50, TC-53 |
| REQ-12 | TC-17, TC-41, TC-50, TC-68 |
| REQ-13 | TC-18, TC-19, TC-20, TC-50, TC-70 |
| REQ-14 | TC-21, TC-22, TC-42, TC-51 |
| REQ-15 | TC-23, TC-51 |
| REQ-16 | TC-24, TC-25, TC-52 |
| REQ-17 | TC-26, TC-52 |
| REQ-18 | TC-27, TC-53 |
| REQ-19 | TC-28, TC-29, TC-30, TC-54, TC-67 |
| REQ-20 | TC-31, TC-55 |
| REQ-21 | TC-32, TC-33, TC-65 |
| REQ-22 | TC-34, TC-64, TC-69 |
| REQ-23 | TC-35, TC-48 |

## Open questions
### Q1. Is a cart that is exactly 30 days old deleted?
Why it matters: The REQ-05 scenario says empty at 30 days. ADR-01 says "older than" 30 days.

| Option | Result | Cost |
|---|---|---|
| A. Yes. An age of 30 days or more gives an empty cart | Agrees with the scenario and REQ-05 | Developer does not follow the ADR-01 words exactly |
| B. No. Only an age above 30 days gives an empty cart | Agrees with ADR-01 | The scenario needs an age above 30 days |

Default used: A
Reviewer action: choose A or B

### Q2. How do we measure the 1-second target?
Why it matters: The target is for the shown result. A load tool sees only the server answer.

| Option | Result | Cost |
|---|---|---|
| A. Server p95 under load, plus browser timing of 20 opens and 20 changes during the load. Each p95 is 1 s or less | Covers the server and the page | Two measurements. Test network, not a shopper network |
| B. Server p95 under load only | Simple and repeatable | Does not prove the shown result |

Default used: A
Reviewer action: choose A or B

### Q3. What does an empty quantity field do on an add?
Why it matters: REQ-01 gives quantity 1 for none. REQ-08 rejects text that is not a whole number.

| Option | Result | Cost |
|---|---|---|
| A. An empty field is "no quantity". Add 1 | Agrees with REQ-01 | A cleared field adds a product |
| B. Reject with "Enter a whole number of 1 or more" | No add by mistake | Only an absent field gives 1 |

Default used: A
Reviewer action: choose A or B

### Q4. What happens to a stored cart with more lines than a lowered limit?
Why it matters: TH-01 makes such a cart empty and clears the store. A config change can then delete carts.

| Option | Result | Cost |
|---|---|---|
| A. Follow TH-01. The cart is empty | Agrees with solution.md. One simple check | Shoppers lose carts after the limit goes down |
| B. Keep up to 50 stored lines and reject only new lines | No lost carts | Solution and codec change |

Default used: A
Reviewer action: choose A or B
