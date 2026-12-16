---
artifact: quality-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  test-spec.md: 1f46d331c607b46cbbe2118a02ac61f9022c014f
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
FAIL. 20 of 21 REQ pass, and 1 major defect is open (D-02).
REQ-08 now permits the moved ports 7556 and 8556, and part 1 of TC-56 passes on `demo`.
Only part 2 of TC-56, the port check from another host, did not run. A person must run it (Q1). No new code task is necessary.

## Verdict
FAIL

## Criteria trace
There is no CI run link. QE ran the tests on 2026-12-16.
- "Local" = a clean clone of `019e23f` (T-15 merged), Node 24.12. `npm test`: 280 unit, 38 smoke and 123 scenarios pass. `test:proxy`: 6 pass. The rework command: 93 pass. Lint passes. `npm audit --omit=dev`: 0 findings.
- `npm run test:deploy` without the E2E flag: 65 pass, 12 skip, 0 fail.
- "Live" = the running `demo` services at `e827aab`. `src/` is the same in `019e23f`. QE ran TC-48, TC-49, TC-56 part 1, TC-62, TC-64, TC-65 and TC-66: 7 pass, 0 skip. QE used a scratch copy of `e2e.test.js` with the image tag `e827aab` and no deploy or restore step.
- "Earlier" = not run again. The evidence is from the E2E run on `bda3977` in earlier quality reports. From `bda3977` to `019e23f`, only `smoke.js` changed in `src/`.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-44 | pass | Local pass |
| REQ-02 | TC-02, TC-49, TC-52, TC-74, TC-75 | pass | Local pass. TC-49 live. Live: 3 services run, `app` healthy. TC-52, TC-75 earlier (D-10) |
| REQ-03 | TC-03, TC-05, TC-06, TC-45 | pass | Local pass, with the real failed build |
| REQ-04 | TC-07, TC-08, TC-46 | pass | Unit pass. TC-46 earlier (D-09, D-10) |
| REQ-05 | TC-10, TC-11, TC-53 | pass | Unit pass. Live: both images have the tag and the revision label `e827aab` |
| REQ-06 | TC-12, TC-13, TC-14, TC-54 | pass | Unit pass. TC-54 earlier (D-07) |
| REQ-07 | TC-15, TC-16, TC-55 | pass | Unit pass. TC-55 earlier (D-07) |
| REQ-08 | TC-17, TC-56, TC-67, TC-68, TC-69, TC-80 | fail | Local pass, with TC-80. TC-56 part 1 live: only `proxy` publishes, only 7556 and 8556, and 3000 is refused. **TC-56 part 2 not run** (D-02) |
| REQ-09 | TC-18, TC-57, TC-58 | pass | TC-18 pass. TC-57, TC-58 earlier (D-08, D-10) |
| REQ-10 | TC-09, TC-47 | pass | Local pass |
| REQ-11 | TC-19, TC-20, TC-59, TC-70, TC-71, TC-73, TC-76 | pass | Local pass. TC-59 live, no port variables set for the command: 5 `PASS`, exit 0 |
| REQ-12 | TC-22, TC-23, TC-60, TC-72, TC-77 | pass | Local pass, with `products: []`. TC-60 not run (D-07, D-11) |
| REQ-13 | TC-24, TC-25, TC-61 | pass | Unit pass. TC-61 live: 5 runs, each 0.14 s or less |
| REQ-14 | TC-26, TC-27 | pass | Local pass |
| REQ-15 | TC-28, TC-29, TC-62 | pass | Local pass. TC-62 live |
| REQ-16 | TC-30, TC-31, TC-32, TC-50, TC-63 | pass | Local pass. Live smoke check `thin page` passes. TC-63 (4 browsers) not run (D-07) |
| REQ-17 | TC-33 | pass | Local pass |
| REQ-18 | TC-34, TC-35, TC-36, TC-37, TC-38, TC-51 | pass | Local pass. TC-51 live: copies for 2026-12-15 and 2026-12-16 are in `/backups` (D-05) |
| REQ-19 | TC-39, TC-40, TC-41 | pass | Local pass |
| REQ-20 | TC-42, TC-48, TC-64, TC-78 | pass | Local pass. TC-48 and TC-64 live: 0 findings, with the exclusions in Risks |
| REQ-21 | TC-43, TC-65, TC-66, TC-79 | pass | Local pass. TC-65 and TC-66 live: 0 outside addresses (D-12) |

Review of the merged code:
- T-15 matches the plan. It changes only test code, the README and dev notes. TC-80 proves that a missing port value and an open port 3000 fail.
- ADR-03 holds. TH-16 to TH-24 each have a control and a test.
- Quality targets met: smoke in 30 s or less, `smoke.js` with 0 packages, 0 audit findings. Not proven: 4 browsers at 360 px (TC-63), availability, p95 (P-01).

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01 | closed | REQ-11 | Fixed by T-12 |
| D-02 | major | REQ-08 | No person or agent ran TC-56 part 2 from another host. The test spec says that TC-56 is not a pass without it. The earlier cause (moved ports) is closed by PR #104 |
| D-03 | closed | REQ-20 | Fixed by T-13. TC-64 passes live |
| D-04 | closed | REQ-21 | Fixed by T-14. TC-66 passes live |
| D-05 | minor | REQ-18 | On a new host, `backup` starts before the seed step. The first copy can have 0 products, and the next copy comes on the next UTC day |
| D-06 | minor | REQ-03 | `npm test` does not run `tests/deploy/` or `tests/proxy/`. The configured test command misses TC-78, TC-79 and TC-80 |
| D-07 | minor | REQ-06 | TC-51, TC-53, TC-54, TC-55, TC-60, TC-61 and TC-63 have no automated test |
| D-08 | minor | REQ-09 | TC-57 needs `sudo` with no password prompt |
| D-09 | minor | REQ-04 | TC-46 allows 600 s and does not check the cause of the failure |
| D-10 | minor | REQ-02 | No full `SHOPLITE_E2E=1` run exists on `019e23f`. TC-46, TC-52, TC-57, TC-58 and TC-75 have no new run |
| D-11 | minor | REQ-12 | TC-77 has a test only for `products: []`. The other 4 cases have no test. The test for TC-76 has the label "TC-19" |
| D-12 | minor | REQ-21 | TC-66 counts each private address (10/8, 172.16/12, 192.168/16) as inside the `demo` host. A connection from `proxy` to another host on the LAN passes |
| D-13 | minor | REQ-08 | `remote-ports.js` does not detect or print the client host or `SHOPLITE_HOST`. QE ran it on the `demo` host against `127.0.0.1` and got 3 `PASS` lines, so its output alone does not prove part 2 |

## Risks
- TC-64 does not scan 3 upstream files in `node_modules` (dev notes T-13) or the files in the `gitleaks` default allowlist, for example `package-lock.json`.
- TC-66 reads TCP sockets only. It can miss UDP traffic and very short connections.
- A firewall that rejects port 3000 can give `ECONNREFUSED` in part 2 even if the port is published. Part 1 of TC-56 covers this case.
- The full E2E run stops the `shoplite` project (TC-46). Deploy again after it.
- A rollback to a commit before T-09 fails on a host with moved ports.

## Open questions
### Q1. How does a person close REQ-08?
Why it matters: REQ-08 is the only failed REQ. The last proof it needs comes from a second host, which this run does not have.

| Option | Result | Cost |
|---|---|---|
| A. Run `SHOPLITE_HOST=<demo address> HTTP_PORT=7556 HTTPS_PORT=8556 node tests/deploy/remote-ports.js` on another host. Record both host names and the output, then run QE again | REQ-08 can pass as written | A second host with Node 22 and the code repo. The firewall must allow 7556 and 8556 |
| B. Accept part 1 of TC-56 as enough, and change the test spec to make part 2 optional | No second host | Nobody proves the ports from outside the host. A test spec change and a new QE run |
| C. Accept the missing run as a risk at the gate | No more work now | The verdict stays FAIL, and TH-17 has no proof from outside |

Default used: A
Why the default: It is 1 command. Only this option tests what REQ-08 says: connections from outside the host.
Reviewer action: choose A, B or C
