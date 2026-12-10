---
artifact: demo-report
pbi: 62
status: approved
harness_version: 1.20.0
template_version: 1.1.0
upstream:
  requirements.md: 32714175a5b6e02a7988cac1c3b4096b48e8ab5d
  deployment.md: 0c1205bcc87e3fdf21df2104386e8159930f6a13
  quality-report.md: 90317f158b3d8e5479486d9e8d63e7da4ac594b4
decisions: {}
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
REWORK. The deploy of commit bda3977 failed, so I ran 0 of 21 scenarios.
`proxy` could not bind port 80. A person did not yet set `HTTP_PORT` and `HTTPS_PORT`.

## Verdict
REWORK

## Scenarios
| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Compose file defines the project | not run | `deployment.md` Result is FAILED |
| REQ-02 | Deploy starts all services | not run | `deployment.md` Result is FAILED |
| REQ-03 | A failed step stops the deploy | not run | `deployment.md` Result is FAILED |
| REQ-04 | An app that is not healthy fails the deploy | not run | `deployment.md` Result is FAILED |
| REQ-05 | Deploy tags images with the commit | not run | `deployment.md` Result is FAILED |
| REQ-06 | Deploy again keeps the products | not run | `deployment.md` Result is FAILED |
| REQ-07 | Host file is optional | not run | `deployment.md` Result is FAILED |
| REQ-08 | Only the proxy ports are open | not run | `deployment.md` Result is FAILED |
| REQ-09 | The app starts again after it exits | not run | `deployment.md` Result is FAILED |
| REQ-10 | Health check answers | not run | `deployment.md` Result is FAILED |
| REQ-11 | Smoke command runs all checks | not run | `deployment.md` Result is FAILED |
| REQ-12 | Smoke command reports a failed check | not run | `deployment.md` Result is FAILED |
| REQ-13 | Smoke command is short | not run | `deployment.md` Result is FAILED |
| REQ-14 | Smoke file has no package dependency | not run | `deployment.md` Result is FAILED |
| REQ-15 | Certificate trust depends on the host name | not run | `deployment.md` Result is FAILED |
| REQ-16 | The thin page loads with no shop feature | not run | `deployment.md` Result is FAILED |
| REQ-17 | The thin page loads with no shop feature | not run | `deployment.md` Result is FAILED |
| REQ-18 | Daily backup has no orders | not run | `deployment.md` Result is FAILED |
| REQ-19 | Old copies are deleted | not run | `deployment.md` Result is FAILED |
| REQ-20 | No secret values | not run | `deployment.md` Result is FAILED |
| REQ-21 | No outside connections | not run | `deployment.md` Result is FAILED |

## Findings
| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| F-01 | bug | REQ-02 | major | The deploy of bda3977 did not start all services. `deployment.md` records that `proxy` could not bind port 80, and that `proxy` and `backup` stay in state `Created`. All 5 smoke checks failed with status 404. | open |

## Risks
- This report uses `deployment.md` only. I did not open the app or check the host again.
- To deploy, a person must do T-06.2, T-09.1 and T-09.2: set `HTTP_PORT=8080` and `HTTPS_PORT=8443`. Then run the deploy again.
- A new deploy alone does not give ACCEPTED. The smoke check `products` is expected to fail until a developer fixes D-01.
- The quality report is FAIL. D-01 to D-04 are major, and D-05 to D-09 are minor.
- With ports 8080 and 8443, the text of REQ-08 is not true (D-02, quality report Q1).
- REQ-20 has no secret scan until a person installs `gitleaks` (T-08.1).
