---
artifact: quality-report
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  test-spec.md: 3518633da1192a92ab12fd232dfa4a69bd61d34a
decisions: {}
template: quality-report
section_lines:
  Criteria trace: 40
  Defects: 20
no_na:
  - Summary
  - Verdict
  - Criteria trace
---

# Quality report: Checkout and place order

## Summary
All 17 REQ pass on merged `develop` (commit 4b61997, T-10). 403 unit, 41 smoke, 147 scenarios and 2 load tests pass. Lint, format and audit pass.
The proxy test (TC-56, TH-08 part) cannot run in this sandbox. Config review shows the rate limit covers `/checkout`. 0 defects.

## Verdict
PASS

## Criteria trace
Commands: `npm run test:unit`, `test:smoke`, `test:load`, `npx cucumber-js`, `npm run lint`, `npm audit --omit=dev`. Browser and axe cases TC-38, TC-40, TC-47, TC-49, TC-50, TC-58 and TC-59 run as the 6 scenarios of `tests/features/checkout/browser.feature`. Test case IDs in test files may differ from `test-spec.md`. This report maps by REQ and scenario.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-02, TC-03, TC-49 | pass | Unit and feature runs pass. Axe scenario passes with 0 errors |
| REQ-02 | TC-04, TC-05 | pass | `checkout-service-view` and `checkout-router-orders` tests pass |
| REQ-03 | TC-06 | pass | `checkout-router` test and review feature pass |
| REQ-04 | TC-07, TC-08, TC-50 | pass | `checkout-input` tests pass. Field error link scenario passes |
| REQ-05 | TC-09 to TC-15, TC-62 | pass | `checkout-input` tests reject non-text values and extra fields. Router tests give 400 before any database call |
| REQ-06 | TC-16 to TC-19, TC-52, TC-53, TC-54, TC-61 | pass | `checkout-orders`, `orders-schema` and place feature pass. An old database file keeps its data. Code reads price from the database |
| REQ-07 | TC-20, TC-21 | pass | `reference.js` uses 16 random bytes. Unit tests pass |
| REQ-08 | TC-22, TC-23 | pass | One immediate transaction. Rollback test passes |
| REQ-09 | TC-24 to TC-27 | pass | Unit and integration tests pass. Stock stays unchanged |
| REQ-10 | TC-28, TC-29, TC-51, TC-56 | pass | `test:load`: 100 competing placements keep stock at 0 or more. p95 is 2.9 ms at 500 requests. Proxy part of TC-56 not run (see Risks) |
| REQ-11 | TC-30, TC-31 | pass | Service and router tests pass |
| REQ-12 | TC-32, TC-33, TC-34, TC-57, TC-58, TC-59 | pass | Service and store tests pass. `checkout-page` test shows the body holds `seenTotal` 950. Browser scenario "price change after the review" shows the message and the new total "20.00 EUR", 0 orders, cart and form kept. F-01 is fixed |
| REQ-13 | TC-35, TC-36 | pass | Unique token test passes. Repeated submit scenario passes |
| REQ-14 | TC-37, TC-38 | pass | Confirmation test and browser scenario "cart is cleared" pass |
| REQ-15 | TC-39, TC-40 | pass | Rollback test passes. Browser scenario "cart and values stay" passes |
| REQ-16 | TC-41 to TC-46, TC-60 | pass | `checkout-cleanup` and `orders-schema` tests pass for 29, 30 and 31 days. `CLEANUP_INTERVAL_MIN` takes 1 to 1440, default 60. Backup copy has no order rows |
| REQ-17 | TC-47, TC-48, TC-55 | pass | 360 px browser scenario passes. Method, content type and CORS tests pass |

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| N/A | N/A | N/A | No defect found. Finding F-01 from the demo is fixed by T-10 |

## Risks
- The proxy test (`npm run test:proxy`, TC-56 part for TH-08) failed here. The sandbox has no container capabilities and has only 1 non-loopback address. This is not a code fault. The `Caddyfile` rate limit has no path filter, so it covers `/checkout`. Run `npm run test:proxy` on a host with a container runtime.
- `npm audit --omit=dev` shows 0 vulnerabilities. This meets the Definition of Done.
- Unpaid orders hold stock until the 30-day cleanup (Q1 and Q3 defaults). A demo catalog can run out of stock.
- The load test uses 500 requests on one machine. It is not a long soak test.
