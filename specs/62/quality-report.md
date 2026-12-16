---
artifact: quality-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  test-spec.md: 3d1fdbbb3598e8effdd65c34b6e5991e71b31577
decisions: {}
---

# Quality report: Foundation: deployment base

## Summary
PASS. All 21 REQ have passing evidence, and no major defect is open.
The operator ran the live E2E tests on `demo` at `628dc9f`. QE ran the local tests, and TC-51, TC-53, TC-54 and TC-55 in a throwaway Podman project.
The owner accepts TC-56 part 2 from a network namespace and does not require TC-85 (PBI #62). TC-60, TC-61 and TC-63 did not run (D-07).

## Verdict
PASS

## Criteria trace
There is no CI run link. All runs are from 2026-12-16. `abfa3ac` differs from `628dc9f` only in the TC-81 assertion (code PR #86).
- "Local" = QE run at `abfa3ac`, Node 24.12, Podman 4.9.3. Passed: 293 unit tests, 39 smoke tests and 123 scenarios. Passed: 109 tests of test-spec step 3 and lint. `test:proxy`: 7 of 7, with TC-69 and TC-84. TC-84 also passed by name. `test:deploy` without the E2E flag: 75 pass, 14 skip.
- "Live" = operator record in PBI #62, `SHOPLITE_E2E=1 npm run test:deploy` on `demo` at `628dc9f`: 88 pass, 1 fail, 0 skipped. The failure was TC-81, which then passed live with the PR #86 fix. QE did not repeat this run.
- "Isolated" = QE run on the `demo` host with the merged `deploy.sh` and Compose file of `628dc9f`. Only the project name, the image names and the ports (loopback) changed. The `shoplite` containers did not change.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-44 | pass | Local |
| REQ-02 | TC-02, TC-49, TC-52, TC-74, TC-75 | pass | Local. Live: TC-49, TC-52, TC-75 |
| REQ-03 | TC-03, TC-05, TC-06, TC-45 | pass | Local. Live: TC-45 |
| REQ-04 | TC-08, TC-46 | pass | Local: TC-08. Live: TC-46 |
| REQ-05 | TC-10, TC-11, TC-53 | pass | Local. Isolated: TC-53, the printed commit ID equals the tag and the label of both images |
| REQ-06 | TC-12, TC-14, TC-54 | pass | Local. Isolated: TC-54, deploys of current, `7c2453b`, then current each exit 0. The 3 product rows have the same hash after each |
| REQ-07 | TC-15, TC-55 | pass | Local. Isolated: TC-55, exit 0 with no `demo.env`, then exit 0 with the file, and `proxy` has `SITE_ADDRESS=shoplite.localhost` |
| REQ-08 | TC-17, TC-56, TC-67, TC-68, TC-69, TC-80, TC-81, TC-84 | pass | Local. Live: TC-56 part 1, TC-81. TC-56 part 2 from a network namespace: 8080 and 8443 accepted, 3000 refused, accepted by the owner (D-02) |
| REQ-09 | TC-18, TC-57, TC-58 | pass | Local: TC-18. Live: TC-57, TC-58 |
| REQ-10 | TC-09, TC-47, TC-83 | pass | Local |
| REQ-11 | TC-19, TC-20, TC-59, TC-70, TC-71, TC-73, TC-76 | pass | Local. Live: smoke exits 0 in TC-66, and gives 5 `PASS` in TC-75 |
| REQ-12 | TC-22, TC-23, TC-60, TC-72, TC-77 | pass | Local, with `products: []`. TC-60 not run (D-07, D-11) |
| REQ-13 | TC-24, TC-25, TC-61 | pass | Local: the 30 s deadline fails each check that is not done (TC-25). Live: smoke exits 0 in TC-66 and TC-75, so it ended before the deadline. TC-61 not run (D-07) |
| REQ-14 | TC-26 | pass | Local |
| REQ-15 | TC-28, TC-29, TC-62 | pass | Local: TC-29 rejects a self-signed certificate for `example.org`. Live: TC-62 as automated, which is weaker (D-15) |
| REQ-16 | TC-30, TC-32, TC-50, TC-63, TC-85 | pass | Local. Live: the smoke check `thin page` passes over HTTPS in TC-75. TC-63 not run (D-07). The owner does not require TC-85 |
| REQ-17 | TC-33 | pass | Local |
| REQ-18 | TC-34, TC-35, TC-36, TC-37, TC-38, TC-51 | pass | Local. Isolated: TC-51, source with 5 products and 2 orders, 1 copy with 5 products, 0 orders and no order marker in its bytes |
| REQ-19 | TC-39, TC-40, TC-41, TC-82 | pass | Local. Live: TC-82 |
| REQ-20 | TC-42, TC-48, TC-64, TC-78 | pass | Local: TC-42, TC-78. Live: TC-48, TC-64 |
| REQ-21 | TC-43, TC-65, TC-66, TC-79 | pass | Local: TC-43, TC-79. Live: TC-65 for `app` and `backup`, TC-66. No `proxy` part of TC-65 (D-17) |

Review of the merged code:
- T-01 to T-22 were reviewed up to `628dc9f`. The only later commit changes 1 test assertion and no file in `src/`.
- The TC-81 assertion now accepts `slirp_add_hostfwd failed`, which does not name the port. The test still requires a failed exit and no `deployed` line.
- Threats TH-16 to TH-24 have passing controls in the tests above, with the test limits in D-12, D-15, D-16 and D-17.

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01, D-03, D-04, D-08, D-09, D-14 | closed | REQ-04, REQ-08, REQ-09, REQ-11, REQ-20, REQ-21 | Fixed by T-12, T-13 and T-20, T-14, T-19, T-18 and T-22 |
| D-02 | closed | REQ-08 | TC-56 part 2 ran from a separate network namespace. The owner accepts this for the MVP. No run from a second machine exists |
| D-10 | closed | REQ-02 | The live E2E run exists for `628dc9f`. TC-85 did not run, and the owner does not require it for the MVP |
| D-05 | minor | REQ-18 | On a new host, `backup` starts before the seed step. The first copy can have 0 products |
| D-06 | minor | REQ-03 | `npm test` does not run `tests/deploy/` or `tests/proxy/` |
| D-07 | minor | REQ-06 | TC-51, TC-53, TC-54, TC-55, TC-60, TC-61 and TC-63 have no automated test. QE ran the first 4 by script. TC-60, TC-61 and TC-63 have no run, so the 4-browser Compatibility target is not proven |
| D-11 | minor | REQ-12 | TC-77 has a test only for `products: []`. The other 4 cases have no test |
| D-12 | minor | REQ-21 | TC-66 counts each private address as inside the `demo` host. A connection to another host on the LAN passes |
| D-13 | minor | REQ-08 | `remote-ports.js` does not print the client host or `SHOPLITE_HOST`. Its output alone does not prove where it ran |
| D-15 | minor | REQ-15 | The automated TC-62 accepts `tlsv1 alert`. It can pass when smoke never checks a certificate. TC-62 as written did not run |
| D-16 | minor | REQ-02 | TC-49 skips its audit assertion when stderr matches `network` or a connection error. An audit that cannot run can pass |
| D-17 | minor | REQ-21 | TC-65 has no test of `proxy` against host `127.0.0.1` and `10.0.2.2` |
| D-18 | minor | REQ-21 | From code review, not reproduced: TC-66 counts a viewer with a public address as an outbound connection, so the test can fail with no defect |
| D-19 | minor | REQ-02 | New. `src/server.js` has no SIGTERM handler, and Node runs as PID 1. QE saw Podman wait 10 s and then send SIGKILL to `app`. A stop or a redeploy is slower and ends requests with no drain. `backup.js` already has the handler |

## Risks
- The live results and the owner acceptance come from the operator record in PBI #62. QE has no raw log of that run.
- QE could not send requests to the live app: the harness blocks `localhost` for this role. This report does not prove which commit serves viewers now.
- No run from a second physical machine exists. The D-14 fix has proof from TC-84 on rootless Podman, and no 2-host proof on `demo` (TC-85).
- The p95 load test is in P-01. Availability needs monitoring.
- QE ran the local tests on Node 24.12. The image and the test spec use Node 22.
- Services do not start again after a host reboot. This is a known MVP limit.
