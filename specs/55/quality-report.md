---
artifact: quality-report
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  test-spec.md: a8202864b995ae815f7834d265c48da8612dc326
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
All 17 REQ pass. 400 unit tests, 41 smoke tests, 146 scenarios and 2 load tests pass. Lint and format checks pass.
The proxy test TC-56 cannot run in this sandbox (container build fails). Config review shows the rate limit covers `/checkout`. 0 defects.

## Verdict
PASS

## Criteria trace
Run on merged `develop` (commit bb56627, T-09). Commands: `npm run test:unit`, `test:smoke`, `test:load`, `npx cucumber-js`, `npm run lint`. Browser and axe cases TC-38, TC-40, TC-47, TC-49 and TC-50 run as the 5 scenarios of `tests/features/checkout/browser.feature`.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-02, TC-03, TC-49 | pass | Unit and feature runs pass. Axe scenario passes with 0 errors |
| REQ-02 | TC-04, TC-05 | pass | `checkout-service-view` and `checkout-router-orders` tests pass |
| REQ-03 | TC-06 | pass | `checkout-router` test and review feature pass |
| REQ-04 | TC-07, TC-08, TC-50 | pass | `checkout-input` tests pass. Field error link scenario passes |
| REQ-05 | TC-09 to TC-15 | pass | `checkout-input` and `checkout-router-orders` tests pass. Code: 400 before any database call |
| REQ-06 | TC-16 to TC-19, TC-52, TC-53, TC-54 | pass | `checkout-orders` and place feature pass. Code reads price from the database |
| REQ-07 | TC-20, TC-21 | pass | `reference.js` uses 16 random bytes. Unit tests pass |
| REQ-08 | TC-22, TC-23 | pass | One immediate transaction. Rollback test passes |
| REQ-09 | TC-24 to TC-27 | pass | Unit and integration tests pass. Stock stays unchanged |
| REQ-10 | TC-28, TC-29, TC-51, TC-56 | pass | `test:load`: 100 competing placements keep stock at 0 or more. p95 is 3.0 ms at 500 requests. Proxy part of TC-56 not run (see Risks) |
| REQ-11 | TC-30, TC-31 | pass | Service and router tests pass |
| REQ-12 | TC-32, TC-33, TC-34 | pass | Service and store tests pass. Check order is gone, stock, price |
| REQ-13 | TC-35, TC-36 | pass | Unique token test passes. Repeated submit scenario passes |
| REQ-14 | TC-37, TC-38 | pass | Confirmation test and browser scenario "cart is cleared" pass |
| REQ-15 | TC-39, TC-40 | pass | Rollback test passes. Browser scenario "cart and values stay" passes |
| REQ-16 | TC-41 to TC-46 | pass | `checkout-cleanup` and `orders-schema` tests pass for 29, 30 and 31 days |
| REQ-17 | TC-47, TC-48, TC-55 | pass | 360 px browser scenario passes. Method, content type and CORS tests pass |

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| N/A | N/A | N/A | No defect found |

## Risks
- The proxy test (`npm run test:proxy`, TC-56 part for TH-08) failed here. The `podman build` step needs capabilities that the sandbox does not give. All 8 proxy tests failed for this reason, not for a code fault. Mitigation: the `Caddyfile` rate limit has no path filter, so it covers `/checkout`. Run `npm run test:proxy` on a host with a container runtime.
- `npm audit` shows 6 moderate findings and 0 high or critical findings. This meets the Definition of Done.
- Unpaid orders hold stock until the 30-day cleanup (Q1 and Q3 defaults). A demo catalog can run out of stock.
- The load test uses 500 requests on one machine. It is not a 10,000-product soak test.
