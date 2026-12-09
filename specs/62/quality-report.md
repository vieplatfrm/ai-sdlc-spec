---
artifact: quality-report
pbi: 62
status: approved
harness_version: 1.19.1
template_version: 1.1.0
upstream:
  test-spec.md: 024ee3738ff524e38207c85325137456fd046cbd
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

# Quality report: Foundation: deployment base

## Summary
FAIL. 15 of 21 REQ pass. 6 REQ (REQ-02, REQ-04, REQ-08, REQ-09, REQ-20, REQ-21) have no run-time proof.
All 274 unit, 23 smoke and 123 Cucumber tests pass. Lint passes. The Docker build test passes. The end-to-end tests skip: ports 80 and 443 on the test host are not free.

## Verdict
FAIL

## Criteria trace
Run on the merged commit `2988339` of the code repo (Node 24.12, Docker 29.9). Commands: `npm test`, `npm run test:deploy`, `npm run lint`, `npm audit`. Evidence is the local run on 2026-12-09. "Skipped" means the test needs `SHOPLITE_E2E=1` on the `demo` host.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-44 | pass | Unit and `@REQ-01` Cucumber pass. `compose.yaml` has the 3 services |
| REQ-02 | TC-02, TC-49, TC-52 | fail | TC-02 pass. TC-49 and TC-52 skipped. No real deploy ran (D-01) |
| REQ-03 | TC-03, TC-04, TC-05, TC-06, TC-45 | pass | All pass. TC-45 ran a real failed build: exit not 0, 0 containers |
| REQ-04 | TC-07, TC-08, TC-46 | fail | TC-07, TC-08 pass. TC-46 skipped. The 120 s stop is not proven (D-02) |
| REQ-05 | TC-10, TC-11, TC-53 | pass | TC-10, TC-11 pass. TC-53 has no test (D-07) |
| REQ-06 | TC-12, TC-13, TC-14, TC-54 | pass | TC-12 to TC-14 pass. TC-54 has no test (D-07) |
| REQ-07 | TC-15, TC-16, TC-55 | pass | TC-15, TC-16 pass. TC-55 has no test (D-07) |
| REQ-08 | TC-17, TC-56 | fail | TC-17 pass (static). TC-56 skipped. No port check on a host (D-03) |
| REQ-09 | TC-18, TC-57, TC-58 | fail | TC-18 pass (static). TC-57, TC-58 skipped. No restart proof (D-04) |
| REQ-10 | TC-09, TC-47 | pass | TC-09 pass. `health.feature` passes: 200, `status` `ok` |
| REQ-11 | TC-19, TC-20, TC-59 | pass | TC-19, TC-20 pass. TC-59 has no test (D-07) |
| REQ-12 | TC-21, TC-22, TC-23, TC-60 | pass | TC-21 to TC-23 pass. TC-60 has no test (D-07) |
| REQ-13 | TC-24, TC-25, TC-61 | pass | TC-24, TC-25 pass. TC-61 has no test (D-07) |
| REQ-14 | TC-26, TC-27 | pass | Both pass. Only built-in modules. Runs with no `node_modules` |
| REQ-15 | TC-28, TC-29, TC-62 | pass | TC-28, TC-29 pass: `example.org` is rejected. TC-62 skipped |
| REQ-16 | TC-30, TC-31, TC-32, TC-50, TC-63 | pass | TC-30 to TC-32 and `thin-page.feature` pass. TC-63 has no test (D-07) |
| REQ-17 | TC-33 | pass | Pass: 0 shop words, 0 forms, 0 scripts |
| REQ-18 | TC-34, TC-35, TC-36, TC-37, TC-38, TC-51 | pass | TC-34 to TC-38 and `backup.feature` pass. TC-51 has no test (D-06) |
| REQ-19 | TC-39, TC-40, TC-41 | pass | All pass |
| REQ-20 | TC-42, TC-48, TC-64 | fail | TC-42 pass. TC-48, TC-64 skipped. No secret scan ran (D-05) |
| REQ-21 | TC-43, TC-65, TC-66 | fail | TC-43 pass (static). TC-65, TC-66 skipped. No run-time proof (D-08) |

Other checks:
- Lint and Prettier: pass.
- `npm audit`: 0 high or critical findings. 4 moderate findings in dev tools (`glob`, `minimatch`).
- Pinned versions: `node:22.23.5-bookworm-slim` and Caddy 2.10.2 have a patch version.
- Review against the plan: `USER node`, internal network `backend`, only `proxy` has `ports`, log rotation, `--wait-timeout 120` and the clean work tree check match the plan. TH-16 to TH-24 each have a static or unit test.

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01 | major | REQ-02 | No real deploy and smoke run on a clean host (TC-49, TC-52). T-08 Definition of Done is open. Run `SHOPLITE_E2E=1 npm run test:deploy` on the `demo` host |
| D-02 | major | REQ-04 | TC-46 skipped. Only the fake `docker` shows the 120 s limit |
| D-03 | major | REQ-08 | TC-56 skipped. No check that port 3000 is closed from another host |
| D-04 | major | REQ-09 | TC-57 and TC-58 skipped. The 60 s restart is not shown |
| D-05 | major | REQ-20 | TC-48 and TC-64 skipped. TC-64 only logs a note when `gitleaks` is not there, and does not scan image files. It can pass with no scan |
| D-06 | minor | REQ-18 | TC-51 (backup container writes a copy to the volume) has no test |
| D-07 | minor | REQ-06 | TC-53, TC-54, TC-55, TC-59, TC-60, TC-61 and TC-63 have no test. Rollback and Chrome, Edge, Firefox and WebKit checks are not covered |
| D-08 | major | REQ-21 | TC-65 and TC-66 skipped. No proof that `app` and `backup` open 0 outside connections |

## Risks
- The 6 failed REQ are not code faults. The test host runs other containers on ports 80 and 443, so the end-to-end tests cannot run there.
- Open Question Q1: should the end-to-end run be a hard gate before merge? Options: A. Run on the `demo` host and report again (default). B. Accept the unit evidence and merge. Default used: A.
- Availability 99.0% each month needs monitoring. The p95 load test is in P-01.
- Fix D-05 so that TC-64 fails when `gitleaks` is missing.
