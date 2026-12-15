---
artifact: demo-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  requirements.md: 32714175a5b6e02a7988cac1c3b4096b48e8ab5d
  deployment.md: 98a4a86a8953bc0a9b289b16f1ddef70845135c4
  quality-report.md: 03bb631c90831dd00181872166a0867d92c1c738
decisions: {}
template: demo-report
open_findings: 3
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
REWORK. Commit d2f13e2 is deployed and the 5 smoke checks pass. REQ-08, REQ-20 and REQ-21 fail, so 3 findings are open.
My tools could not reach the deployed app. I used `deployment.md` and `quality-report.md` as evidence.

## Verdict
REWORK

## Scenarios
Evidence comes from `deployment.md` and `quality-report.md`. A network block stopped me from opening https://localhost:8556. "not run" means I have no evidence of my own.

| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Compose file defines the project | pass | Deploy record: 3 services started. I did not list them myself. |
| REQ-02 | Deploy starts all services | pass | Deploy record: DEPLOYED, `app` healthy, 3 services, commit d2f13e2. |
| REQ-03 | A failed step stops the deploy | not run | I could not break a build on the host. Quality report: TC-45 pass in a copy. |
| REQ-04 | An app that is not healthy fails the deploy | not run | I could not stop `app` health on the host. Quality report: unit pass. |
| REQ-05 | Deploy tags images with the commit | pass | Deploy record: images `shoplite-app:d2f13e2` and `shoplite-proxy:d2f13e2`. |
| REQ-06 | Deploy again keeps the products | not run | I did not deploy again. Deploy record: the data volume stayed. |
| REQ-07 | Host file is optional | pass | Deploy record: `deploy.sh` used the host file and exited 0. I did not test a missing file. |
| REQ-08 | Only the proxy ports are open | fail | Deploy record: `proxy` publishes 7556 and 8556, not 80 and 443. Port 3000 is not published. I did not connect from another host. |
| REQ-09 | The app starts again after it exits | not run | I could not stop the app process. TC-57 needs `sudo` (pending person). |
| REQ-10 | Health check answers | pass | Deploy record: `app` healthy, smoke check `health` pass. I did not time it. |
| REQ-11 | Smoke command runs all checks | pass | Deploy record: 5 of 5 checks pass, exit 0. I did not run the command. |
| REQ-12 | Smoke command reports a failed check | not run | I could not empty the product list. Quality report: TC-21 to TC-23 pass. |
| REQ-13 | Smoke command is short | not run | No timing in the deploy record. Quality report: TC-61 not run. |
| REQ-14 | Smoke file has no package dependency | not run | I did not read `smoke.js`. Quality report: TC-26 and TC-27 pass. |
| REQ-15 | Certificate trust depends on the host name | not run | I did not run the command. Quality report: TC-28, TC-29 and TC-62 pass. |
| REQ-16 | The thin page loads with no shop feature | pass | Deploy record: smoke check `thin page` pass. I did not open the page in a browser. |
| REQ-17 | The thin page loads with no shop feature | not run | I did not inspect the page. Quality report: TC-33 pass. |
| REQ-18 | Daily backup has no orders | not run | I could not run the backup. Quality report: tests pass. First copy on a new host can be empty (D-05). |
| REQ-19 | Old copies are deleted | not run | I could not run 8 backups. Quality report: TC-39 to TC-41 pass. |
| REQ-20 | No secret values | fail | Deploy record: `gitleaks` is not on the host (T-08.1). No secret scan ran. |
| REQ-21 | No outside connections | fail | Quality report: TC-66 cannot see a connection (D-04). No proof for `proxy`. |

## Findings
| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| F-01 | bug | REQ-08 | major | `proxy` publishes the host ports 7556 and 8556, not 80 and 443. The text of REQ-08 is not true on this host (quality report D-02). | open |
| F-02 | bug | REQ-20 | major | No secret scan ran. `gitleaks` is not on the host (T-08.1), and the test passes without it (quality report D-03). | open |
| F-03 | bug | REQ-21 | major | No test can see outgoing connections of `proxy` (quality report D-04). REQ-21 has no proof. | open |

## Risks
- I did not run the scenarios on the app. A person or a run with access to the host must confirm the "pass" rows.
- Open question: how to treat the demo access gap. Option A: record the gap and give REWORK (default). Option B: wait for a run with host access. I used A.
- Q1 of the quality report is open: change REQ-08 to "the 2 proxy ports", or accept the deviation.
- A rollback to a commit before T-09 fails on a host with moved ports.
- Backup, restart and certificate scenarios have no demo evidence.
