---
artifact: quality-report
pbi: 2
status: approved
harness_version: 1.10.1
template_version: 1.1.0
upstream:
  test-spec.md: de4875060483dd065d1a3dbd8c48e4068b2b816d
decisions:
  Q1: A (default)
template: quality-report
section_lines:
  Criteria trace: 40
  Defects: 20
no_na:
  - Summary
  - Verdict
  - Criteria trace
---

# Quality report: Shopping cart

## Summary
PASS: REQ-01 to REQ-23 pass on code commit `287032e`, with 0 major and 8 minor defects.
67 of 72 test cases pass. TC-63, TC-68, TC-69 and TC-72 pass only in part. TC-70 (load) did not run.
The performance target, the ZAP scan and the browsers other than Chrome have no evidence (Q1).

## Verdict
PASS

## Criteria trace
Evidence comes from local QE runs, not from a CI run. The run keys are below the table.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, 02, 37, 44, 57, 66, 71 pass. TC-72 in part | pass | S, P, A. ZAP not run |
| REQ-02 | TC-03, 45 pass | pass | S |
| REQ-03 | TC-04, 40, 45, 58, 59 pass | pass | S |
| REQ-04 | TC-05, 60, 62 pass | pass | S. Limit for a wrong browser clock: D-01 |
| REQ-05 | TC-06, 07, 56 pass. TC-63 in part | pass | S. TC-63: Chrome only |
| REQ-06 | TC-08, 09, 38, 46 pass | pass | S. Limit for a high line limit: D-02 |
| REQ-07 | TC-10, 61, 64 pass | pass | S |
| REQ-08 | TC-11, 12, 43, 47 pass | pass | S |
| REQ-09 | TC-13, 36, 49 pass | pass | S |
| REQ-10 | TC-14, 49 pass | pass | S |
| REQ-11 | TC-15, 16, 39, 50, 53 pass | pass | S. D-04 |
| REQ-12 | TC-17, 41, 50 pass. TC-68 in part | pass | S. No axe check of a 50-line cart |
| REQ-13 | TC-18, 19, 20, 50 pass. TC-70 not run | pass | S, T. D-05 |
| REQ-14 | TC-21, 22, 42, 51 pass | pass | S |
| REQ-15 | TC-23, 51 pass | pass | S |
| REQ-16 | TC-24, 25, 52 pass | pass | S |
| REQ-17 | TC-26, 52 pass | pass | S |
| REQ-18 | TC-27, 53 pass | pass | S |
| REQ-19 | TC-28, 29, 30, 54, 67 pass | pass | S. D-08 |
| REQ-20 | TC-31, 55 pass | pass | S |
| REQ-21 | TC-32, 33, 65 pass | pass | S |
| REQ-22 | TC-34, 64 pass. TC-69 in part | pass | S. TC-69: Chrome only. D-03, D-06 |
| REQ-23 | TC-35, 48 pass | pass | S |

| Key | Run and result |
|---|---|
| S | Node 24: `npm test` passes 230 unit tests and 119 scenarios, with browser scenarios in Chrome. `npm run lint` passes |
| S (coverage) | `npm run coverage`: `src/cart` 100% of lines, `src/public` 96.7% |
| S (Node 22) | Container with no network: 230 unit tests and 87 scenarios pass. 32 browser scenarios fail, because the container has no Chrome |
| P | `npm run test:proxy` with Caddy in Docker: 5 of 5 pass |
| A | `npm audit`: 0 high or critical, 4 moderate. With `--omit=dev`: 0 findings |
| T | In process, no HTTP: service and view of 50 lines, 10,000 products, 2,000 calls: p95 0.48 ms. This is not TC-70 |

Review of the merged code: it follows ADR-01 to ADR-04. The code has a control for each of TH-01 to TH-09.
The file names `cart.mjs`, `cart-page.mjs` and `cart-add.mjs` differ from the plan (dev notes T-06 and T-07).

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01 | minor | REQ-04 | A browser clock 30 days or more ahead of the server makes the stored cart look old. The browser store deletes it on the next read. A QE run of `readCart` confirmed this |
| D-02 | minor | REQ-06 | `CART_MAX_LINES` above about 500 lets a cart exceed the 4 kB body limit. By code review, the cart page then gets 413 and deletes the cart |
| D-03 | minor | REQ-22 | A successful change shows no message. The focus moves to an empty status element, so a screen reader hears nothing |
| D-04 | minor | REQ-11 | An edited store with a very large quantity gives an inexact total, for example "85568392920039410.76 EUR". Only that shopper sees it |
| D-05 | minor | REQ-13 | `tests/load/cart.js` does not exist, so TC-70 cannot run as written |
| D-06 | minor | REQ-22 | No test setup runs the browser scenarios in Firefox, Edge or Safari (test spec step 6) |
| D-07 | minor | REQ-01 | The dev notes of T-05 say that CI does not run `npm run test:proxy`. TH-05 then has no check on each PR |
| D-08 | minor | REQ-19 | A browser request has no time limit. A request that hangs shows no message and blocks the next changes until a reload |

## Risks
- The p95 target of 1 second has no evidence for the server under load or for the browser (TC-70).
- No OWASP scan ran, so the Security target "0 high or critical findings" has no scan evidence.
- Firefox, Edge and Safari did not run. Safari can delete the cart after 7 days with no visit (solution Q4).
- The QE harness blocks network access to a running local app. Thus TC-70, ZAP and the other browser checks did not run.
- A database lock can block the whole app for up to 3 seconds (ADR-04).
- Existing products get stock 0 after the deploy. Set the stock and copy `catalog.db` before the release.
- The app still listens on all interfaces (PBI #1 D-03). A client can then bypass the proxy rate limit without a firewall.
- The 99.5% availability target needs production monitoring.

## Open questions
### Q1. Do you accept PASS while some release checks did not run?
Why it matters: TC-70 did not run, and TC-63, TC-68, TC-69 and TC-72 ran only in part. The test spec puts TC-70 to TC-72 before a release.

| Option | Result | Cost |
|---|---|---|
| A. Accept PASS. A person runs the missing checks before the release | The PBI can close now | The release needs a separate check. A slow cart or a scan finding shows late |
| B. Change the verdict to FAIL until the missing checks pass | All evidence is complete before the merge | Needs a load script, a ZAP run, and Firefox, Edge and Safari |

Default used: A
Reviewer action: choose A or B
