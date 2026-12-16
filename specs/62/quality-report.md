---
artifact: quality-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  test-spec.md: 4903aac7cfbc8cbf4cfd2b5247c383c8c213b667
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
FAIL. 10 of 21 REQ pass, 0 fail and 11 have no result for a required live test on the `demo` host.
T-22 fixes D-14: TC-84 passes on rootless Podman at `628dc9f` and fails at `7c2453b`. QE found no major code defect.
The open major defects are the missing live runs (D-02, D-10). A person must deploy `628dc9f` and run them (Q1).

## Verdict
FAIL

## Criteria trace
There is no CI run link. QE ran the tests on 2026-12-16 in a clean clone of `628dc9f` (T-22 merged), with Node 24.12 and Podman 4.9.3.
- "Local" = 293 unit tests, 39 smoke tests, 123 scenarios and the 109 tests of test-spec step 4 pass. `test:proxy`: 7 pass, with TC-69 and TC-84. `test:deploy` without the E2E flag: 75 pass, 14 skip. Lint passes. `npm audit --omit=dev`: 0 findings. Some tests are in more than one command.
- "Probe" = QE ran the merged Compose file as a throwaway project, with its own name, images, volumes and ports. It is supporting evidence. It is not a run of a test case on `demo`.
- "not run" = the local tests pass, but a required live or manual test case has no result for `628dc9f`. QE ran no test against the `demo` deploy.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-44 | pass | Local pass. TC-44 ran with `podman compose` |
| REQ-02 | TC-02, TC-49, TC-52, TC-74, TC-75 | not run | Local pass. Probe: 3 services run, `app` healthy, in 26 s. TC-52 and TC-75 need a deploy (D-10) |
| REQ-03 | TC-03, TC-05, TC-06, TC-45 | pass | Local pass. TC-45 ran a real Podman build that fails |
| REQ-04 | TC-08, TC-46 | not run | TC-08 pass. TC-46 skipped (D-10) |
| REQ-05 | TC-10, TC-11, TC-53 | not run | Unit pass. TC-53 has no run and no automated test (D-07) |
| REQ-06 | TC-12, TC-14, TC-54 | not run | Unit pass. Probe: 45 products with the same hash after `7c2453b`, `628dc9f`, then `7c2453b`. TC-54 no run (D-07) |
| REQ-07 | TC-15, TC-55 | not run | Unit pass. TC-55 has no run and no automated test (D-07) |
| REQ-08 | TC-17, TC-56, TC-67, TC-68, TC-69, TC-80, TC-81, TC-84 | not run | Local pass, with TC-84 (D-14 closed). Probe: only `proxy` publishes, on 2 ports. TC-56 and TC-81 not run (D-02, D-10) |
| REQ-09 | TC-18, TC-57, TC-58 | not run | TC-18 pass. Probe: after `kill -9`, `/health` gave 200 in 2 s. TC-57 and TC-58 skipped (D-10) |
| REQ-10 | TC-09, TC-47, TC-83 | pass | Local pass, with the health check script on a Unix socket and the old-socket case |
| REQ-11 | TC-19, TC-20, TC-59, TC-70, TC-71, TC-73, TC-76 | pass | Local pass. Probe: 5 of 5 smoke checks pass on moved ports. TC-59 not run on `demo` (D-10) |
| REQ-12 | TC-22, TC-23, TC-60, TC-72, TC-77 | pass | Local pass, with `products: []`. TC-60 not run (D-07, D-11) |
| REQ-13 | TC-24, TC-25, TC-61 | not run | Unit pass. REQ-13 names a running `demo`, and TC-61 has no run (D-07) |
| REQ-14 | TC-26 | pass | Local pass |
| REQ-15 | TC-28, TC-29, TC-62 | pass | Local pass. TC-29 uses a real TLS server. TC-62 not run (D-15) |
| REQ-16 | TC-30, TC-32, TC-50, TC-63, TC-85 | not run | App tests pass. Probe: smoke check `thin page` passes over HTTPS. TC-63 and TC-85 not run (D-07, D-10) |
| REQ-17 | TC-33 | pass | Local pass |
| REQ-18 | TC-34, TC-35, TC-36, TC-37, TC-38, TC-51 | pass | Local pass. Probe: `backup` wrote `shoplite-2026-12-16.db`. TC-51 has no automated test (D-05, D-07) |
| REQ-19 | TC-39, TC-40, TC-41, TC-82 | pass | Local pass. Probe: each service has a 10 MB log limit. TC-82 not run on `demo` (D-10) |
| REQ-20 | TC-42, TC-48, TC-64, TC-78 | not run | TC-42 and TC-78 pass. TC-48 and TC-64 skipped. A skip of these is not a pass (D-10) |
| REQ-21 | TC-43, TC-65, TC-66, TC-79 | not run | TC-43 and TC-79 pass. Probe: `app` and `backup` get `ENETUNREACH`, and `proxy` cannot reach a host loopback listener. TC-65 and TC-66 skipped (D-10, D-17) |

Review of the merged code (`7c2453b..628dc9f`, and the earlier review of T-01 to T-21):
- T-22 matches ADR-05. `proxy` uses the slirp4netns port handler, `app` listens only on a `0660` Unix socket, and `edge` is gone.
- Threats: TH-04 holds in TC-84. A second client address has its own limit, and a false `X-Forwarded-For` does not reset the limit. TH-20 holds for `app` and `backup` in the probe.
- Quality targets: the probe supports Reliability (restart) and Flexibility (rollback in 25 s). Deploy time on a clean host and the 4 browsers are not proven. p95 is in P-01.

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01 | closed | REQ-11 | Fixed by T-12 |
| D-02 | major | REQ-08 | TC-56 part 2, from another host, has no run against a Podman deploy |
| D-03 | closed | REQ-20 | Fixed by T-13, moved to Podman by T-20. TC-78 passes |
| D-04 | closed | REQ-21 | Fixed by T-14. TC-79 passes |
| D-05 | minor | REQ-18 | On a new host, `backup` starts before the seed step. The first copy can have 0 products |
| D-06 | minor | REQ-03 | `npm test` does not run `tests/deploy/` or `tests/proxy/`, which hold TC-45, TC-69, TC-78, TC-79, TC-80 and TC-84 |
| D-07 | minor | REQ-06 | TC-51, TC-53, TC-54, TC-55, TC-60, TC-61 and TC-63 have no automated test. A full E2E run does not close them |
| D-08 | closed | REQ-09 | Fixed in code by T-19. The live run of TC-57 is in D-10 |
| D-09 | closed | REQ-04 | Fixed in code by T-18. The live run of TC-46 is in D-10 |
| D-10 | major | REQ-02 | No `SHOPLITE_E2E=1` run exists for `628dc9f`. TC-46, TC-48, TC-52, TC-56 part 1, TC-57, TC-58, TC-59, TC-62, TC-64, TC-65, TC-66, TC-75, TC-81 and TC-82 have no result. TC-85 needs 2 hosts and has no run |
| D-11 | minor | REQ-12 | TC-77 has a test only for `products: []`. The other 4 cases have no test |
| D-12 | minor | REQ-21 | TC-66 counts each private address as inside the `demo` host. A connection to another host on the LAN passes |
| D-13 | minor | REQ-08 | `remote-ports.js` does not print the client host or `SHOPLITE_HOST`. Its output alone does not prove that it ran from another host |
| D-14 | closed | REQ-08 | Fixed by T-22. QE ran TC-84: pass at `628dc9f`. The same test at `7c2453b` fails, with 429 for client B on its first request |
| D-15 | minor | REQ-15 | TC-62 accepts `tlsv1 alert`. It can pass when the proxy ends the handshake and smoke never checks a certificate |
| D-16 | minor | REQ-02 | TC-49 skips its audit assertion when stderr matches `network` or a connection error. An audit that cannot run can pass |
| D-17 | minor | REQ-21 | TC-65 in the test spec requires the `proxy` check against host `127.0.0.1` and `10.0.2.2`. T-22 did not add it to `e2e.test.js`. The control works in the probe, but no test guards it |
| D-18 | minor | REQ-21 | From code review, not reproduced: `proxy` now sees real client addresses in `/proc/net/tcp`. TC-66 counts each public remote address as outbound, so a viewer with a public address during the run can fail it |

## Risks
- The fix of D-14 is not deployed. The Podman project `shoplite` still runs `7c2453b` on 8080 and 8443, so 1 client can lock out all users there now. Docker still serves `019e23f` on 7556 and 8556.
- TC-46 runs `down` on the project `shoplite`. A full E2E run stops the Podman demo. Deploy again after it.
- TC-84 needs 2 non-loopback IPv4 addresses that no NAT rule rewrites. It fails on a host that does not have them.
- QE ran the tests on Node 24.12. The image and the test spec use Node 22.
- TC-64 excludes 3 upstream files and the `gitleaks` default allowlist. TC-66 reads TCP sockets only.

## Open questions
### Q1. Who gets the live test results for `628dc9f`?
Why it matters: QE cannot give PASS without them, and another QE run alone gives the same FAIL.

| Option | Result | Cost |
|---|---|---|
| A. A person does plan Rework round 4: cutover, deploy `628dc9f`, E2E run, TC-56 part 2, TC-85 and the D-07 cases. Then QE runs again | Proof for the commit that viewers get | Manual work on 2 hosts. The E2E run stops the demo for a time |
| B. Allow an agent run to deploy and run the E2E tests on `demo`. A person does only the 2-host cases | Less manual work | A policy change. An agent can stop the live project |
| C. Accept the local and probe evidence at the gate | No more runs before the demo | No proof from another host. D-02 and D-10 stay open, with a named owner for the risk |

Default used: A
Why the default: The plan already has these steps, and A needs no policy change.
Reviewer action: choose A, B or C
