---
artifact: quality-report
pbi: 1
status: approved
harness_version: 1.6.1
template_version: 1.1.0
upstream:
  test-spec.md: c4651fcf5dc3264aec3ed2c3b98b16e32e48f33c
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

# Quality report: Product catalog

## Summary
PASS: REQ-01 to REQ-17 pass on code commit `0d24cff`, and 7 minor defects are open, with 0 major.
65 of 66 test cases pass (TC-64 only in part). TC-66 did not run. Edge and real Safari did not run.

## Verdict
PASS

## Criteria trace
Evidence comes from local QE runs on 2026-12-05, not from a CI run. The run keys are below the table.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, 02, 03, 36, 37, 54, 58, 59, 60, 65 pass. TC-66 not run | pass | S, P, L (p95 2.27 ms), Z. TC-66: D-04 |
| REQ-02 | TC-04, 05, 38, 53, 56 pass | pass | S |
| REQ-03 | TC-06, 07, 08, 39 pass | pass | S. Limit for accented names: D-01 |
| REQ-04 | TC-09, 10, 40, 63 pass | pass | S. TC-63: axe and width scenarios in Chrome |
| REQ-05 | TC-11, 12, 41 pass | pass | S |
| REQ-06 | TC-13, 14, 42 pass | pass | S |
| REQ-07 | TC-15, 16, 43, 55, 62 pass. TC-64 pass in part | pass | S, L (p95 1.92 ms), B. Edge not run |
| REQ-08 | TC-17, 18, 44 pass | pass | S |
| REQ-09 | TC-19, 20, 45 pass | pass | S |
| REQ-10 | TC-21, 35, 46 pass | pass | S. Limit for bad stored slugs: D-02 |
| REQ-11 | TC-22, 23, 47, 61 pass | pass | S, L (p95 2.42 ms). D-02 |
| REQ-12 | TC-24, 48 pass | pass | S |
| REQ-13 | TC-25, 49 pass | pass | S |
| REQ-14 | TC-26, 50 pass | pass | S |
| REQ-15 | TC-27, 28, 51 pass | pass | S |
| REQ-16 | TC-29, 38, 43 pass | pass | S |
| REQ-17 | TC-30, 31, 32, 33, 34, 52, 57 pass | pass | S, P |

| Key | Run and result |
|---|---|
| S | `npm test` on Node 24: 95 unit tests and 72 scenarios pass. `npm run lint` passes. Line coverage of `src/catalog` is 100% |
| S (Node 22) | 95 unit tests and 66 scenarios pass. 6 browser scenarios did not start: the container has no Chrome |
| P | `npm run test:proxy` with Caddy in Docker: 4 of 4 pass (TC-57, TC-58, TC-59) |
| L | k6, 50 requests/s, 5 min for each page type, 10,000 products, 50 categories: 0 errors. QE script, HTML and JSON mixed, same host |
| B | List, filter and details work in Chrome 157, Firefox 159 and WebKit 27.2 |
| Z | ZAP baseline on `/products`: 0 high alerts, 3 medium alert types. `npm audit`: 0 high or critical |

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01 | minor | REQ-03 | The sort ignores case for ASCII letters only. The order is "apple", "Zebra", "Äpfel", "Éclair" |
| D-02 | minor | REQ-11 | A stored slug such as `Home_Office` shows as a category (REQ-10), but its filter is empty. No check stops such a slug |
| D-03 | minor | REQ-01 | The app listens on all interfaces. Without a firewall, a client can bypass the proxy controls (TH-04, TH-05, TH-06) |
| D-04 | minor | REQ-01 | The code repo has no restart policy, health probe setup or database backup (Reliability target). TC-66 cannot run |
| D-05 | minor | REQ-01 | The code repo commands run no `npm audit` (TH-09) and no coverage check. The solution and test spec expect both in CI |
| D-06 | minor | REQ-01 | Pages have no CSP, anti-clickjacking or `X-Content-Type-Options` header. `X-Powered-By` shows Express |
| D-07 | minor | REQ-11 | `tests/load/catalog.js` and a Playwright test setup for the 4 browsers do not exist (test spec steps 7 and 8) |

## Risks
- Edge and real Safari are not tested. WebKit is only a substitute for Safari.
- The Reliability target (99.5% each month) has no evidence (D-04).
- The load result comes from one developer host with no proxy and no network delay. Production times will be higher.
- The ZAP scan used the app without Caddy and with sample data.
- The Caddy image tags have no digest. Nobody checked for newer security releases.
- PBI #1 still has the label "needs-human". product.md shows that no human agreed the acceptance criteria.

## Open questions
### Q1. Do you accept PASS while some release checks did not run?
Why it matters: TC-66, Edge and real Safari have no result. The test spec runs these checks before a release.

| Option | Result | Cost |
|---|---|---|
| A. Accept PASS. Run the 3 checks and fix D-03 and D-04 before the release | The PBI can close now | The release needs a separate check |
| B. Change the verdict to FAIL until the 3 checks pass | All evidence is complete before the merge | Needs Edge, Safari and a restart policy |

Default used: A
Reviewer action: choose A or B
