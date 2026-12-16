---
artifact: quality-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  test-spec.md: a14e10a29830041ade5df90e34576dc992085c69
decisions:
  Q1: A (default)
  Q2: A (default)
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
FAIL. 10 of 21 REQ pass, 1 fails and 10 have no run on a Podman deploy.
On rootless Podman, `proxy` sees all clients as one address, so 1 client can lock out all users (D-14, major).
Fix D-14 first (Q1). Then a person does the cutover, runs the live tests and runs QE again (D-02, D-10).

## Verdict
FAIL

## Criteria trace
There is no CI run link. QE ran the tests on 2026-12-16 in a clean clone of `7c2453b` (T-21 merged), with Node 24.12 and Podman 4.9.3.
- "Local" = 282 unit tests, 39 smoke tests, 123 scenarios and the 109 tests of test-spec step 4 pass. `test:proxy`: 6 pass on Podman. `test:deploy` without the E2E flag: 75 pass, 14 skip. Lint passes. `npm audit --omit=dev`: 0 findings. Some tests are in more than one command.
- "Live" = a deploy of `7c2453b` on Podman. **QE ran no live test.** The `demo` host still runs `019e23f` on Docker. A person must do the cutover of plan Q5 before the first live run.
- "not run" = the local tests pass, but a required live test has no result. Results from earlier reports are from Docker and do not count here.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-44 | pass | Local pass. TC-44 ran with `podman compose` |
| REQ-02 | TC-02, TC-49, TC-52, TC-74, TC-75 | not run | Local pass, `npm audit` 0 findings. TC-52 and TC-75 need a deploy (D-10) |
| REQ-03 | TC-03, TC-05, TC-06, TC-45 | pass | Local pass. TC-45 failed at `RUN false` in a real Podman build |
| REQ-04 | TC-08, TC-46 | not run | TC-08 pass. TC-46 skipped. The new health check never ran in a Podman deploy (D-10) |
| REQ-05 | TC-10, TC-11, TC-53 | not run | Unit pass. TC-53 has no run and no automated test (D-07) |
| REQ-06 | TC-12, TC-13, TC-14, TC-54 | not run | Unit pass. TC-54 has no run and no automated test (D-07) |
| REQ-07 | TC-15, TC-16, TC-55 | not run | Unit pass. TC-55 has no run and no automated test (D-07) |
| REQ-08 | TC-17, TC-56, TC-67, TC-68, TC-69, TC-80, TC-81 | fail | Local pass, with TC-69 on Podman. The published port hides the client address (D-14). TC-56 both parts and TC-81 not run (D-02, D-10) |
| REQ-09 | TC-18, TC-57, TC-58 | not run | TC-18 pass. TC-57 and TC-58 skipped. A skip of TC-57 is not a pass (D-10) |
| REQ-10 | TC-09, TC-47 | pass | Local pass, with the health check script against 200 and 500 |
| REQ-11 | TC-19, TC-20, TC-59, TC-70, TC-71, TC-73, TC-76 | pass | Local pass, with the defaults 8080 and 8443. TC-59 not run live (D-10) |
| REQ-12 | TC-22, TC-23, TC-60, TC-72, TC-77 | pass | Local pass, with `products: []`. TC-60 not run (D-07, D-11) |
| REQ-13 | TC-24, TC-25, TC-61 | not run | Unit pass. REQ-13 names a running `demo`, and TC-61 has no run (D-07) |
| REQ-14 | TC-26, TC-27 | pass | Local pass |
| REQ-15 | TC-28, TC-29, TC-62 | pass | Local pass. TC-29 uses a real TLS server. TC-62 not run (D-15) |
| REQ-16 | TC-30, TC-32, TC-50, TC-63 | not run | App tests pass. The page was not loaded over HTTPS from a Podman deploy. TC-63 not run (D-07) |
| REQ-17 | TC-33 | pass | Local pass |
| REQ-18 | TC-34, TC-35, TC-36, TC-37, TC-38, TC-51 | pass | Local pass. TC-51 not run on Podman (D-05, D-07) |
| REQ-19 | TC-39, TC-40, TC-41, TC-82 | pass | Local pass. TC-82 (log limit, TH-21) not run (D-10) |
| REQ-20 | TC-42, TC-48, TC-64, TC-78 | not run | TC-42 and TC-78 pass. TC-48 and TC-64 skipped. A skip of these is not a pass (D-10) |
| REQ-21 | TC-43, TC-65, TC-66, TC-79 | not run | TC-43 and TC-79 pass. TC-65 and TC-66 skipped. A skip of these is not a pass (D-10) |

Review of the merged code (`019e23f..7c2453b`):
- T-16 to T-21 match their tasks. The changes to `src/` are the ports, the health check script and the Podman calls in `deploy.sh`.
- Threats: the move to a rootless bridge breaks the per-client rate limit of TH-04 (D-14). The proxy tests use `--network host`, so they do not see it.
- Quality targets: Security fails on D-14. Reliability, deploy time, rollback time and 4 browsers are not proven on Podman. p95 is in P-01.

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01 | closed | REQ-11 | Fixed by T-12 |
| D-02 | major | REQ-08 | TC-56 part 2, from another host, has no run against a Podman deploy |
| D-03 | closed | REQ-20 | Fixed by T-13, moved to Podman by T-20. TC-78 passes |
| D-04 | closed | REQ-21 | Fixed by T-14. TC-79 passes |
| D-05 | minor | REQ-18 | On a new host, `backup` starts before the seed step. The first copy can have 0 products. The cutover makes this case real |
| D-06 | minor | REQ-03 | `npm test` does not run `tests/deploy/` or `tests/proxy/`, which hold TC-45, TC-69, TC-78, TC-79 and TC-80 |
| D-07 | minor | REQ-06 | TC-51, TC-53, TC-54, TC-55, TC-60, TC-61 and TC-63 have no automated test. A full E2E run does not close them |
| D-08 | closed | REQ-09 | Fixed in code by T-19: TC-57 uses `podman unshare` and no `sudo`. Its live run is in D-10 |
| D-09 | closed | REQ-04 | Fixed in code by T-18: TC-46 checks the 120 s limit and the cause. Its live run is in D-10 |
| D-10 | major | REQ-02 | No `SHOPLITE_E2E=1` run exists on Podman. TC-46, TC-48, TC-52, TC-56 part 1, TC-57, TC-58, TC-62, TC-64, TC-65, TC-66, TC-75, TC-81 and TC-82 have no result |
| D-11 | minor | REQ-12 | TC-77 has a test only for `products: []`. The other 4 cases have no test |
| D-12 | minor | REQ-21 | TC-66 counts each private address as inside the `demo` host. A connection to another host on the LAN passes |
| D-13 | minor | REQ-08 | `remote-ports.js` does not print the client host or `SHOPLITE_HOST`. Its output alone does not prove that it ran from another host |
| D-14 | major | REQ-08 | On a rootless Podman bridge, Caddy sees each client as `10.89.0.2`, and `rate_limit` keys on `{remote_host}`. All clients share 1 limit (600 requests each minute). Reproduced with the merged proxy image and limit 3: client `127.0.0.2` got 502, 502, 502, 429. Then `127.0.0.3` and `192.168.10.16` got 429 on their first request (502 = passed the limit, no upstream). Effect: 1 client can lock out all users (TH-04) |
| D-15 | minor | REQ-15 | TC-62 accepts `tlsv1 alert`. It can pass when the proxy ends the handshake and smoke never checks a certificate |
| D-16 | minor | REQ-02 | TC-49 skips its audit assertion when stderr matches `network` or a connection error. An audit that cannot run can pass |

## Risks
- QE reproduced D-14 with the merged proxy image on 1 temporary bridge network, from 3 addresses of the `demo` host. QE did not test from a second machine or with the full Compose project.
- The cutover before a fix of D-14 puts the lock-out on the `demo` host. The p95 load test of P-01 (50 requests/s) would also hit the shared limit.
- Next steps after the fix of D-14 merges: a person does the cutover, then runs `SHOPLITE_E2E=1 npm run test:deploy`, TC-56 part 2 and the manual cases of D-07. Live results from before the fix can become invalid.
- TC-46 runs `down` on the project `shoplite`. A full E2E run stops the Podman demo. Deploy again after it.
- QE ran the tests on Node 24.12. The image and the test spec use Node 22.
- TC-64 excludes 3 upstream files and the `gitleaks` default allowlist. TC-66 reads TCP sockets only.

## Open questions
### Q1. How does the project fix the shared rate limit (D-14)?
Why it matters: TH-04 needs a limit for each client. On the merged Podman design, 1 client can block all users.

| Option | Result | Cost |
|---|---|---|
| A. The TL plans a rework task: `proxy` gets the real client address on rootless Podman, with a regression test on a bridge network | TH-04 holds as designed | A short spike and 1 task. ADR-03 can need an update |
| B. Replace the per-client limit with a higher limit for the whole site | Small config change | 1 client can still use the full limit. TH-04 must change |
| C. Accept the shared limit for the MVP | No code work | A known denial of service on the demo. The risk needs an owner |

Default used: A
Why the default: Only A keeps the security control that the project already decided on.
Reviewer action: choose A, B or C
