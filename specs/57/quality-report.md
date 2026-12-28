---
artifact: quality-report
pbi: 57
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  test-spec.md: 6dad8a105e7f00bdfa89fdc382c6e39a3f514355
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

# Quality report: View an order

## Summary
All 11 REQ pass. Unit, smoke, load and 161 Cucumber scenarios pass. Lint and `npm audit` are clean.
The live proxy tests (TC-43 rate limit) could not run here. A static config test covers them. One minor defect is open.

## Verdict
PASS

## Criteria trace
Runs were local on the merged `develop` code (T-01 to T-07), with a clean `npm ci`. No CI run link exists yet.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-02, TC-03, TC-39 | pass | `orders-router.test.js` TC-02, `checkout-views.test.js` link to `/orders/<reference>`, `smoke.test.js` TC-39. Scenario "Open an order without sign-in" |
| REQ-02 | TC-04 to TC-10, TC-42 | pass | `orders-views.test.js`, `orders-helpers.test.js`, `orders-repository.test.js`. `formatMinor` uses integer math. Names are escaped |
| REQ-03 | TC-11, TC-12 | pass | `orders-views.test.js` TC-12. Total comes from `total_minor` in the repository |
| REQ-04 | TC-13 to TC-18 | pass | `orders-views.test.js` TC-13..16, `orders-service.test.js` TC-17 (constant equals the CHECK), `orders-router.test.js` TC-38 |
| REQ-05 | TC-19, TC-20, TC-46 | pass | `orders-router.test.js` TC-19. `orders-load.test.js` TC-46 passes (p95 under 500 ms at 50 requests/s) |
| REQ-06 | TC-21 to TC-28, TC-39, TC-41 | pass | `orders-helpers.test.js`, `orders-router.test.js` TC-24, TC-25, TC-41. Scenarios "Order not found" and "Order deleted at 30 days" |
| REQ-07 | TC-29, TC-30, TC-43, TC-47 | pass | `orders-router.test.js` TC-29, `orders-load.test.js` TC-43 (1,000 guesses, same bytes), `proxy-config.test.js` TC-43 and TC-47. Live proxy run not done (D-01) |
| REQ-08 | TC-31, TC-32 | pass | `orders-router.test.js` TC-31. The query in `repository.js` names no delivery column |
| REQ-09 | TC-33, TC-34, TC-44 | pass | `orders-router.test.js` TC-33 and TC-44. `repository.js` has only `SELECT` in one transaction. 503 body has no stack trace |
| REQ-10 | TC-35, TC-36, TC-45 | pass | Scenarios in `orders/browser.feature`: 360 px for the order, not-found and error pages. Axe check has 0 errors |
| REQ-11 | TC-37, TC-38, TC-40 | pass | Scenario "Privacy headers". `orders-router.test.js` TC-38 for 405 and 503. Smoke test checks the headers |

Test results:

| Command | Result |
|---|---|
| `npm run test:unit` | 456 of 456 pass |
| `npm run test:smoke` | 48 of 48 pass |
| `npx cucumber-js` | 161 of 161 scenarios pass |
| `npm run test:load` | 4 of 4 pass |
| `npm run lint` | pass |
| `npm audit --audit-level=high` | 0 high or critical findings |
| `npm run test:proxy` | not run: 9 of 9 fail (D-01) |

Review of the merged diff against the plan:
- TH-01 to TH-10 each have a control in the code and a test. The route reads with bound parameters and the shape test runs first.
- The router sets the three privacy headers before any method check. The fixed 404 body does not hold the reference.
- Quality targets: load p95 and 360 px are tested. WCAG 2.2 AA is checked with axe on 2 pages and the error page is tested at 360 px.

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01 | minor | REQ-07 | `npm run test:proxy` cannot run in the QE sandbox. The image build fails (`podman build`, no `CAP_DAC_OVERRIDE`). TC-84 also needs 2 non-loopback addresses. The live check of the `/orders` rate limit (TH-09) is not done. The static config test passes. Run `npm run test:proxy` on a host with podman before release |

## Risks
- The live proxy rate limit for `/orders` has no run in this report (D-01). The config has one global limit with no path matcher.
- The proxy writes no access log today (TC-47 passes). A later `log` directive would store references in the log.
- P-02 may add payment states. The page then gives 503 until `PAYMENT_STATES` and the CHECK change together (ADR-10).
- `npm ci` reports 6 moderate findings. The plan sets the gate at high, and `npm audit --omit=dev` shows 0.
