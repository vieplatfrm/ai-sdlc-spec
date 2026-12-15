---
artifact: quality-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  test-spec.md: 322311c016965524f45aab5f3088e43f4aabbde0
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
FAIL. 18 of 21 REQ pass. REQ-08, REQ-20 and REQ-21 fail, and 3 major defects are open (D-02, D-03, D-04).
T-12 fixed the smoke `products` check (old D-01). REQ-11 now passes. T-12 did not touch the other 3 major defects.

## Verdict
FAIL

## Criteria trace
Local run on 2026-12-15 of code commit `d2f13e2` (T-12 merged), in a scratch copy (Node 24.12, Docker 29.10). There is no CI run link.
- `npm run test:unit` (280 pass), `npm run test:smoke` (38 pass), `npx cucumber-js` (123 scenarios pass), `npm run test:proxy` (6 pass), `npm run lint` (pass), `npm audit --omit=dev` (0 findings).
- `npm run test:deploy`: 13 pass, 12 skip (E2E gate). TC-45 (real build) passes in a git copy.
- End-to-end (E2E) did not run in this round. No hook-free access to the `demo` host was possible. Evidence "E2E (bda3977)" is from the round 1 run. From `bda3977` to `d2f13e2` only `smoke.js`, its test and the workflow pin changed.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-44 | pass | Unit pass. E2E (bda3977): TC-44 pass |
| REQ-02 | TC-02, TC-49, TC-52, TC-74, TC-75 | pass | Unit pass, audit 0 findings. E2E (bda3977): deploy exit 0, 3 services, `app` healthy. TC-75 failed only at smoke (old D-01, now fixed). Not run again (D-10) |
| REQ-03 | TC-03, TC-04, TC-05, TC-06, TC-45 | pass | All pass, including the real failed build |
| REQ-04 | TC-07, TC-08, TC-46 | pass | Unit pass. E2E (bda3977): TC-46 pass, 34 s |
| REQ-05 | TC-10, TC-11, TC-53 | pass | Unit pass. E2E (bda3977): tags and labels equal the commit |
| REQ-06 | TC-12, TC-13, TC-14, TC-54 | pass | Unit pass. E2E (bda3977): 45 products unchanged |
| REQ-07 | TC-15, TC-16, TC-55 | pass | Unit pass. E2E (bda3977): `proxy` got the file value |
| REQ-08 | TC-17, TC-56, TC-67, TC-68, TC-69 | fail | Unit and proxy tests pass. Ports are not 80 and 443 on this host, and no other host checked (D-02, Q1) |
| REQ-09 | TC-18, TC-57, TC-58 | pass | TC-18, TC-58 pass. E2E (bda3977): restart in about 10 s. TC-57 needs `sudo` (D-08) |
| REQ-10 | TC-09, TC-47 | pass | Both pass |
| REQ-11 | TC-19, TC-20, TC-59, TC-70, TC-71, TC-73, TC-76 | pass | Unit pass. The test "TC-19: ... real createApp" is TC-76: it passes (code diff reads `products`). TC-59 not run again (D-10) |
| REQ-12 | TC-21, TC-22, TC-23, TC-60, TC-72, TC-77 | pass | TC-21 to TC-23, TC-72 pass. TC-77 has no test for `items` only, `null` or a non-array (D-11). The code fails each case |
| REQ-13 | TC-24, TC-25, TC-61 | pass | Unit pass. TC-61 not run |
| REQ-14 | TC-26, TC-27 | pass | Both pass |
| REQ-15 | TC-28, TC-29, TC-62 | pass | All pass |
| REQ-16 | TC-30, TC-31, TC-32, TC-50, TC-63 | pass | Tests pass. TC-63 (4 browsers) not run |
| REQ-17 | TC-33 | pass | Pass |
| REQ-18 | TC-34, TC-35, TC-36, TC-37, TC-38, TC-51 | pass | Tests pass. The first copy on a new host is empty (D-05) |
| REQ-19 | TC-39, TC-40, TC-41 | pass | All pass |
| REQ-20 | TC-42, TC-48, TC-64 | fail | TC-42 passes. TC-64 returns with no failure when `gitleaks` is missing (`e2e.test.js` line 235). No secret scan ran (D-03) |
| REQ-21 | TC-43, TC-65, TC-66 | fail | TC-43 passes. TC-66 cannot see a connection: `spawnSync` blocks the sampler (`e2e.test.js` line 324). No proof for `proxy` (D-04) |

Review of the merged code:
- The T-12 diff changes 1 field in `smoke.js` and its test. It matches the plan. ADR-03 and ADR-04 still hold.
- TH-16 to TH-24 each have a control and a test. TH-18 and TH-20 have no run-time proof (D-03, D-04).
- Quality targets met: `smoke.js` with 0 packages, 0 high or critical audit findings.
- Quality targets not proven: 4 browsers at 360 px (TC-63), availability, p95 (P-01).

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01 | closed | REQ-11 | Fixed by T-12. `smoke.js` reads `products`. TC-76 passes |
| D-02 | major | REQ-08 | The host moves the proxy ports (plan Q3), so REQ-08 is not true word for word. TC-56 ran only from the same host |
| D-03 | major | REQ-20 | TC-64 passes when `gitleaks` is missing and does not scan the image files. Make it fail and add the image scan. Install `gitleaks` on the host |
| D-04 | major | REQ-21 | TC-66 cannot find a connection, because `spawnSync` blocks the sampler. Run smoke with no block |
| D-05 | minor | REQ-18 | On a new host, `backup` starts before the seed step. The first copy has 0 products, and the next copy comes on the next UTC day |
| D-06 | minor | REQ-03 | `npm test` does not run `tests/deploy/` or `tests/proxy/`. The configured test command misses these tests |
| D-07 | minor | REQ-06 | TC-51, TC-53, TC-54, TC-55, TC-60, TC-61 and TC-63 have no automated test |
| D-08 | minor | REQ-09 | TC-57 needs `sudo` with no password prompt |
| D-09 | minor | REQ-04 | TC-46 allows 600 s and does not check the cause of the failure |
| D-10 | minor | REQ-11 | QE did not run the E2E tests on this commit. TC-59 and TC-75 have no proof after T-12 |
| D-11 | minor | REQ-12 | TC-77 has no test. The test for TC-76 has the label "TC-19" |

## Risks
- The deploy to the `demo` host did not include T-12 as far as QE can see. Run `SHOPLITE_E2E=1 npm run test:deploy` there. TC-46 stops the `shoplite` project, so deploy again after it.
- TC-60, TC-61 and TC-63 need a person.
- A rollback to a commit before T-09 fails on a host with moved ports, because that commit needs ports 80 and 443.
- Until D-03 and D-04 are fixed, REQ-20 and REQ-21 cannot pass. Plan Q4 chose not to plan this work. A new rework round is needed, or the reviewer must accept the gap.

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
