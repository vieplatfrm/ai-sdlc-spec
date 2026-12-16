---
artifact: demo-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  requirements.md: 32714175a5b6e02a7988cac1c3b4096b48e8ab5d
  deployment.md: 9dafef4b19f45f3e760560d0a46d23792fa85a7b
  quality-report.md: 11d90af150f11d7ae7364e74d85dd3be42639331
decisions:
  Q1: A (default)
template: demo-report
open_findings: 1
section_lines:
  Scenarios: 40
  Findings: 30
no_na:
  - Summary
  - Verdict
  - Scenarios
---

# Demo report: Foundation: deployment base

## Summary
REWORK. REQ-08 fails: the deploy record for `e827aab` shows host ports 7556 and 8556, not 80 and 443 (F-01).
F-02 and F-03 are closed on QE evidence.
I ran no scenario myself, because the harness blocks network access to `localhost`. A person must decide how to accept this (Q1).

## Verdict
REWORK

## Scenarios
I tried to open https://localhost:8556. The harness answered: `network access to localhost is blocked. Allowed: api.anthropic.com`.
"not run" means that I did not see the behavior. The evidence in those rows is from other roles and is not a demo result.

| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Compose file defines the project | not run | QE: TC-44 lists `app`, `backup`, `proxy`. |
| REQ-02 | Deploy starts all services | not run | DevOps: deploy of `e827aab`, 3 services, `app` healthy. |
| REQ-03 | A failed step stops the deploy | not run | QE: TC-45 pass with a real failed build. |
| REQ-04 | An app that is not healthy fails the deploy | not run | QE: unit pass. TC-46 last passed on `bda3977`. |
| REQ-05 | Deploy tags images with the commit | not run | DevOps: built `shoplite-app:e827aab` and `shoplite-proxy:e827aab`. |
| REQ-06 | Deploy again keeps the products | not run | QE: TC-54 last passed on `bda3977`. No earlier-commit run on `e827aab`. |
| REQ-07 | Host file is optional | not run | QE: unit pass. TC-55 last passed on `bda3977`. |
| REQ-08 | Only the proxy ports are open | fail | Not connected by me. DevOps `docker ps` record (T-09.1, T-09.2): `proxy` publishes 7556 and 8556. No check ran from another host. |
| REQ-09 | The app starts again after it exits | not run | QE: TC-57 and TC-58 last passed on `bda3977`. |
| REQ-10 | Health check answers | not run | DevOps: smoke check `health` pass. QE: TC-47 pass. |
| REQ-11 | Smoke command runs all checks | not run | DevOps: 5 of 5 checks pass on `e827aab`, exit 0. |
| REQ-12 | Smoke command reports a failed check | not run | QE: unit pass. TC-60 (live) not run. |
| REQ-13 | Smoke command is short | not run | QE: TC-61, 5 live runs on `d2f13e2`, each 0.15 s or less. |
| REQ-14 | Smoke file has no package dependency | not run | QE: TC-26 and TC-27 pass. |
| REQ-15 | Certificate trust depends on the host name | not run | QE: TC-62 pass live on `d2f13e2`. |
| REQ-16 | The thin page loads with no shop feature | not run | DevOps: smoke check `thin page` pass. No person or agent opened it in a browser (TC-63 not run). |
| REQ-17 | The thin page loads with no shop feature | not run | QE: TC-33 pass. |
| REQ-18 | Daily backup has no orders | not run | QE: tests pass, TC-51 found 2 daily copies. First copy on a new host can be empty (D-05). |
| REQ-19 | Old copies are deleted | not run | QE: TC-39 to TC-41 pass. |
| REQ-20 | No secret values | not run | QE: TC-64 pass with `gitleaks` 8.30.1, 0 findings, with exclusions. |
| REQ-21 | No outside connections | not run | QE: TC-65 and TC-66 pass live on `d2f13e2`. Limits: D-12, TCP only. |

## Findings
F-01 comes from the deploy record and quality report D-02. I did not observe it on the host.

| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| F-01 | bug | REQ-08 | major | `proxy` publishes the host ports 7556 and 8556, not 80 and 443. The text of REQ-08 is not true on this host (D-02). | open |
| F-02 | bug | REQ-20 | major | No secret scan ran in the earlier demo. T-13 fixed the test, and QE ran TC-64 with 0 findings (D-03 closed). | closed |
| F-03 | bug | REQ-21 | major | No test could see outgoing connections of `proxy` in the earlier demo. T-14 fixed the test, and QE ran TC-66 live with 0 outside addresses (D-04 closed). | closed |

## Risks
- No demo observation exists for any scenario. An ACCEPTED verdict after a fix of F-01 still needs a run or a person with host access.
- Live QE tests ran on `d2f13e2`. QE reports that only `tests/deploy/` and `docs/` changed up to `e827aab`. I did not check this.
- The code repo branch `main` has only the initial commit. A deploy from `main` does not give this app.
- A rollback to a commit before T-09 fails on a host with moved ports.
- How to close REQ-08 is Q1 of the quality report. This report does not decide it.

### Q1. Who runs the demo scenarios on the deployed app?
Why it matters: The harness blocks `localhost` for this role, so the demo step cannot see the app.

| Option | Result | Cost |
|---|---|---|
| A. Keep REWORK. A person runs the main scenarios on the host | Acceptance rests on an observation | Manual work on the host and from 1 other host |
| B. Allow `localhost:7556` and `localhost:8556` for the demo role, then run the demo again | The agent observes the HTTP scenarios | A policy change. Host commands and other-host checks stay manual |
| C. Accept DevOps and QE evidence as demo evidence | No more runs | The demo is no longer an independent check |

Default used: A
Why the default: It needs no policy change and claims nothing that nobody in this step saw.
Reviewer action: choose A, B or C
