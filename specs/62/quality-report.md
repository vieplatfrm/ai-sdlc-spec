---
artifact: quality-report
pbi: 62
status: approved
harness_version: 1.20.0
template_version: 1.1.0
upstream:
  test-spec.md: e7541ae117ade8c3797055b9a49d9816f0f49169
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

# Quality report: Foundation: deployment base

## Summary
FAIL. 17 of 21 REQ pass. REQ-08, REQ-11, REQ-20 and REQ-21 fail, and 4 major defects are open.
The main defect: the smoke check `products` fails on the real app, so a good deploy never passes the smoke command (D-01).

## Verdict
FAIL

## Criteria trace
Local run on 2026-12-10 of code commit `bda3977` (Node 24.12, Docker 29.9). There is no CI run link.
- Repo commands: `npm test` (280 unit, 37 smoke, 123 scenarios pass), `npm run lint` (pass), `npm run test:proxy` (6 pass), `npm run test:deploy` (14 pass, 12 skip).
- End-to-end (E2E): the Docker and E2E test files in a scratch clone, on ports 18080 and 18443. The Compose project was `shoplite-qe62` (see Risks). Result: 10 pass, 3 fail (TC-57, TC-66, TC-75).
- "Docker check": a QE check by hand with `docker` and `deploy.sh`, for a TC with no test or a test that could not run.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-44 | pass | Both pass |
| REQ-02 | TC-02, TC-49, TC-52, TC-74, TC-75 | pass | E2E deploy exit 0, 3 services run, `app` healthy. TC-75 fails only on its smoke step (D-01) |
| REQ-03 | TC-03, TC-04, TC-05, TC-06, TC-45 | pass | All pass. TC-45 ran a real failed build |
| REQ-04 | TC-07, TC-08, TC-46 | pass | All pass. The unhealthy deploy ended in 34 s |
| REQ-05 | TC-10, TC-11, TC-53 | pass | Unit pass. Docker check: image tags and labels equal the commit |
| REQ-06 | TC-12, TC-13, TC-14, TC-54 | pass | Unit pass. Docker check: same, earlier and current commit. 45 products unchanged, 20 s or less |
| REQ-07 | TC-15, TC-16, TC-55 | pass | Unit pass. Docker check: exit 0 with no file and with a file. `proxy` got the file value |
| REQ-08 | TC-17, TC-56, TC-67, TC-68, TC-69 | fail | Only `proxy` publishes, 3000 refused. The ports are not 80 and 443, and no other host checked (D-02, Q1) |
| REQ-09 | TC-18, TC-57, TC-58 | pass | TC-18, TC-58 pass. TC-57 failed on `sudo`. Docker check: `kill -9`, then 1 restart and healthy in about 10 s |
| REQ-10 | TC-09, TC-47 | pass | Both pass |
| REQ-11 | TC-19, TC-20, TC-59, TC-70, TC-71, TC-73 | fail | Unit pass. On the real deploy: `FAIL products: no item list`, exit 1 (D-01) |
| REQ-12 | TC-21, TC-22, TC-23, TC-60, TC-72 | pass | Unit pass. The real run named the failed check and exited 1. TC-60 not run |
| REQ-13 | TC-24, TC-25, TC-61 | pass | Unit pass. The E2E smoke runs ended in a few seconds. TC-61 not run as 5 timed runs |
| REQ-14 | TC-26, TC-27 | pass | Both pass |
| REQ-15 | TC-28, TC-29, TC-62 | pass | All pass |
| REQ-16 | TC-30, TC-31, TC-32, TC-50, TC-63 | pass | Tests pass. Real deploy: `PASS thin page` over HTTPS. TC-63 not run |
| REQ-17 | TC-33 | pass | Pass |
| REQ-18 | TC-34, TC-35, TC-36, TC-37, TC-38, TC-51 | pass | Tests pass. Docker check: 1 copy in `backups`. The first copy is empty (D-05) |
| REQ-19 | TC-39, TC-40, TC-41 | pass | All pass |
| REQ-20 | TC-42, TC-48, TC-64 | fail | TC-42, TC-48 pass. `gitleaks` is not installed, so 0 secret scans ran (D-03) |
| REQ-21 | TC-43, TC-65, TC-66 | fail | TC-43, TC-65 pass for `app` and `backup`. No valid record of connections, and no proof for `proxy` (D-04) |

Review of the merged code:
- The diffs of T-09 to T-11 match the Rework design of the plan. ADR-03 and ADR-04 hold in the code.
- TH-16 to TH-24 each have a control and a test. `/data` is owned by `node`. `npm audit` shows 0 high or critical findings (4 moderate in dev tools).
- Quality targets met: deploy in 10 minutes or less (with a local build cache), rollback by 1 deploy, `smoke.js` with 0 packages.
- Quality targets not proven: 4 browsers at 360 px (TC-63), availability, and p95 (P-01).

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01 | major | REQ-11 | `smoke.js` accepts only an array or `items`. `GET /api/products` returns `products`. The fake shop in `tests/smoke/smoke.test.js` also uses `items`. Fix both. TC-59, TC-75 and TC-66 fail |
| D-02 | major | REQ-08 | The host moves the proxy to other ports (plan Q3), so REQ-08 is not true word for word. TC-56 ran only from the same host |
| D-03 | major | REQ-20 | TC-64 passes when `gitleaks` is missing and does not scan the image files. Make it fail and add the image scan. Install `gitleaks` on the host |
| D-04 | major | REQ-21 | TC-66 cannot find a connection: `spawnSync` blocks the sampler during the smoke run. Run smoke without a block |
| D-05 | minor | REQ-18 | On a new host, `backup` starts before the seed step. The copy of that day holds 0 products, and no new copy comes until the next UTC day |
| D-06 | minor | REQ-03 | `npm test` does not run `tests/deploy/` or `tests/proxy/`. The configured test command and CI miss these tests |
| D-07 | minor | REQ-06 | TC-51, TC-53, TC-54, TC-55, TC-60, TC-61 and TC-63 have no automated test |
| D-08 | minor | REQ-09 | TC-57 needs `sudo` with no password prompt. It failed on this host |
| D-09 | minor | REQ-04 | TC-46 allows 600 s and does not check the cause of the failure |

## Risks
- REQ-02, REQ-04 to REQ-07 and REQ-09 use evidence from `shoplite-qe62`. Only the project name and ports differ. QE did not change `demo`.
- The `demo` environment did not get this commit. The old `shoplite` project (`2988339`, only `app` runs) is unchanged.
- A rollback to a commit before T-09 fails on this host, because that commit needs ports 80 and 443.
- A harness hook blocks `localhost` for QE commands. The E2E tests connected to `localhost` before QE saw this block. QE sent no request after it.
- For that reason, TC-60, TC-61 and TC-63 did not run. A person must run them.
- After the D-01 fix, run `SHOPLITE_E2E=1 npm run test:deploy` on the `demo` host. TC-46 stops the `shoplite` project there.

## Open questions
### Q1. Does REQ-08 pass when the host moves the proxy ports?
Why it matters: It decides if REQ-08 can ever pass on this host.

| Option | Result | Cost |
|---|---|---|
| A. No. Change REQ-08 to "the 2 proxy ports", then run TC-56 from another host | The report checks a true requirement | A requirements change and 1 more host |
| B. Yes. Accept the deviation of plan Q3 | REQ-08 passes now | The text of REQ-08 stays false on this host |

Default used: A
Why the default: A requirement passes only when its text is true.
Reviewer action: choose A or B
