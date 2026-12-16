---
artifact: quality-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  test-spec.md: 78dfbc09e70c19957023d2d6ef6ba3a10acdfcdc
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
T-13 and T-14 closed D-03 and D-04: the secret scan (TC-64) and the connection check (TC-66) ran and pass.
Only REQ-08 fails: `demo` uses host ports 7556 and 8556, not 80 and 443. No new code task can fix this (Q1).

## Verdict
FAIL

## Criteria trace
There is no CI run link. All evidence is from 2026-12-16 unless a row says "not run again".
- Local run in a clean clone of `e827aab` (T-14 merged), Node 24.12.
- Tests: `npm run test:unit` 280 pass, `npm run test:smoke` 38 pass, `npm run test:proxy` 6 pass, `npx cucumber-js` 123 scenarios pass.
- Checks: `npm run lint` passes. `npm audit --omit=dev` has 0 findings.
- `npm run test:deploy` without the E2E flag: 44 pass, 12 skip. TC-45 (real failed build) passes.
- "Live" = the running `demo` services at `d2f13e2`. From `d2f13e2` to `e827aab` only `tests/deploy/` and `docs/` changed. QE ran TC-48, TC-49, TC-56, TC-62, TC-64, TC-65 and TC-66 on these services: 7 pass, 0 skip. QE used a scratch copy of `e2e.test.js` with no deploy or restore step.
- "Not run again" = evidence from the earlier E2E run on `bda3977`. From `bda3977` to `e827aab`, only `smoke.js` changed in `src/`. TC-46, TC-57 and TC-58 stop the live services, so QE did not run them.

| REQ | Test cases | Result | Evidence |
|---|---|---|---|
| REQ-01 | TC-01, TC-44 | pass | Unit pass. TC-44: `config --services` lists `app`, `backup`, `proxy` |
| REQ-02 | TC-02, TC-49, TC-52, TC-74, TC-75 | pass | Unit and TC-49 pass. `deployment.md`: deploy of `d2f13e2`, 3 services, `app` healthy. TC-52, TC-75 not run again (D-10) |
| REQ-03 | TC-03, TC-04, TC-05, TC-06, TC-45 | pass | All pass, with the real failed build |
| REQ-04 | TC-07, TC-08, TC-46 | pass | Unit pass. TC-46 not run again: pass on `bda3977` (D-09, D-10) |
| REQ-05 | TC-10, TC-11, TC-53 | pass | Unit pass. Live: both images have the tag and the revision label `d2f13e2` |
| REQ-06 | TC-12, TC-13, TC-14, TC-54 | pass | Unit pass. TC-54 not run again: 45 products unchanged on `bda3977` |
| REQ-07 | TC-15, TC-16, TC-55 | pass | Unit pass. TC-55 not run again: `proxy` got the file value on `bda3977` |
| REQ-08 | TC-17, TC-56, TC-67, TC-68, TC-69 | fail | Unit and proxy tests pass. Live: only `proxy` publishes, 3000 is refused, but the ports are 7556 and 8556. TC-56 ran from the same host only (D-02) |
| REQ-09 | TC-18, TC-57, TC-58 | pass | TC-18 pass. TC-57, TC-58 not run again: pass on `bda3977`, restart in about 10 s (D-08, D-10) |
| REQ-10 | TC-09, TC-47 | pass | Both pass |
| REQ-11 | TC-19, TC-20, TC-59, TC-70, TC-71, TC-73, TC-76 | pass | Tests pass. TC-59 live, no port variables in the shell: 5 `PASS`, exit 0 |
| REQ-12 | TC-22, TC-23, TC-60, TC-72, TC-77 | pass | Unit pass. QE ran the 5 TC-77 bodies against the `products` check: each fails as expected. TC-60 not run (D-07, D-11) |
| REQ-13 | TC-24, TC-25, TC-61 | pass | Unit pass. TC-61 live: 5 runs, each 0.15 s or less |
| REQ-14 | TC-26, TC-27 | pass | Both pass |
| REQ-15 | TC-28, TC-29, TC-62 | pass | All pass, TC-62 live |
| REQ-16 | TC-30, TC-31, TC-32, TC-50, TC-63 | pass | Tests pass. Live smoke check `thin page` passes. TC-63 (4 browsers) not run |
| REQ-17 | TC-33 | pass | Pass |
| REQ-18 | TC-34, TC-35, TC-36, TC-37, TC-38, TC-51 | pass | Tests pass. TC-51 live: copies for 2026-12-15 and 2026-12-16 are in the volume `backups` (D-05) |
| REQ-19 | TC-39, TC-40, TC-41 | pass | All pass |
| REQ-20 | TC-42, TC-48, TC-64, TC-78 | pass | All pass. TC-64 ran with `gitleaks` 8.30.1 on the repo history, the service logs, `/app` and `/etc/caddy`: 0 findings, with the exclusions in Risks |
| REQ-21 | TC-43, TC-65, TC-66, TC-79 | pass | All pass. TC-65 live: `app` and `backup` reach no outside host. TC-66 live: good samples for 3 services, 0 outside addresses (D-12) |

Review of the merged code:
- T-13 and T-14 match the plan and change only test code and dev notes. ADR-03 and ADR-04 still hold.
- TC-64 fails on a missing `gitleaks`, on a finding and on a scan that reads no data. TC-66 samples during the smoke run and fails on 0 good samples. TC-78 and TC-79 prove this.
- TH-16 to TH-24 each have a control and a test.
- Quality targets met: smoke in 30 s or less, `smoke.js` with 0 packages, 0 audit findings. Not proven: 4 browsers at 360 px (TC-63), availability, p95 (P-01).

## Defects
| ID | Severity | REQ | Description |
|---|---|---|---|
| D-01 | closed | REQ-11 | Fixed by T-12. TC-76 passes |
| D-02 | major | REQ-08 | `proxy` publishes host ports 7556 and 8556 (plan Q3), so the text of REQ-08 is false on this host. TC-56 did not run from another host |
| D-03 | closed | REQ-20 | Fixed by T-13. TC-64 is strict, scans the image folders and passes with real `gitleaks` |
| D-04 | closed | REQ-21 | Fixed by T-14. TC-66 samples during the smoke run and passes on the live services |
| D-05 | minor | REQ-18 | On a new host, `backup` starts before the seed step. The first copy can have 0 products, and the next copy comes on the next UTC day |
| D-06 | minor | REQ-03 | `npm test` does not run `tests/deploy/` or `tests/proxy/`. The configured test command misses TC-78 and TC-79 |
| D-07 | minor | REQ-06 | TC-51, TC-53, TC-54, TC-55, TC-60, TC-61 and TC-63 have no automated test |
| D-08 | minor | REQ-09 | TC-57 needs `sudo` with no password prompt |
| D-09 | minor | REQ-04 | TC-46 allows 600 s and does not check the cause of the failure |
| D-10 | minor | REQ-02 | No full `SHOPLITE_E2E=1` run exists on `e827aab`. TC-46, TC-52, TC-57, TC-58 and TC-75 have no new run |
| D-11 | minor | REQ-12 | TC-77 has a test only for `products: []`. The other 4 cases have no test, but the code handles them. The test for TC-76 has the label "TC-19" |
| D-12 | minor | REQ-21 | TC-66 counts each private address (10/8, 172.16/12, 192.168/16) as inside the `demo` host. A connection from `proxy` to another host on the LAN passes |

## Risks
- TC-64 does not scan 3 upstream files in `node_modules` (dev notes T-13, Q1) or the files in the `gitleaks` default allowlist, for example `package-lock.json`.
- TC-66 reads TCP sockets only. It can miss UDP traffic and very short connections.
- `demo` runs `d2f13e2`, not `e827aab`. The runtime code is the same. A later full E2E run deploys `e827aab`.
- The full E2E run stops the `shoplite` project (TC-46). Deploy again after it.
- A rollback to a commit before T-09 fails on a host with moved ports, because that commit needs ports 80 and 443.

## Open questions
### Q1. How does a person close REQ-08 on this host?
Why it matters: REQ-08 is the only failed REQ. It names ports 80 and 443, and another container holds both.

| Option | Result | Cost |
|---|---|---|
| A. Change REQ-08 to "the 2 proxy ports", then run TC-56 from another host | The report checks a true requirement | A requirements change, an architecture update and 1 more host |
| B. Free ports 80 and 443, deploy on them, then run TC-56 from another host | REQ-08 can pass as written | `ecommerce-control-plane` must stop or move |
| C. Accept the deviation of plan Q3 at the gate | No more work now | The text of REQ-08 stays false, and no other host checks the ports |

Default used: A
Why the default: It keeps the ports that the reviewer chose, and a requirement passes only when its text is true.
Reviewer action: choose A, B or C
