---
artifact: demo-report
pbi: 62
status: approved
harness_version: 1.19.1
template_version: 1.1.0
upstream:
  requirements.md: 32714175a5b6e02a7988cac1c3b4096b48e8ab5d
  deployment.md: 4e1b050655409bf3bcb4c4f626ae85033873747b
  quality-report.md: 5d59dd3f117e705463e8248056ca567a11d576cf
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
REWORK. The deploy of commit 2988339 failed, so I could not run any scenario.
`proxy` could not bind port 80. Another service on the host uses it.

## Verdict
REWORK

## Scenarios
| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-02 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-03 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-04 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-05 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-06 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-07 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-08 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-09 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-10 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-11 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-12 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-13 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-14 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-15 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-16 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-17 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-18 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-19 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-20 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |
| REQ-21 | Not run. The deploy failed. | not run | `deployment.md` Result is FAILED. No ShopLite app to open. |

## Findings
| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| F-01 | bug | REQ-02 | major | The deploy does not leave all 3 services running. `proxy` could not bind port 80 ("port is already allocated"), and `backup` did not run. All 5 smoke checks failed with status 404 from the other service. | open |

## Risks
- No scenario ran on the deployed app. All 21 REQ lack demo evidence.
- The quality report is FAIL (D-01 to D-08). The deploy did not close these defects.
- A developer must make the `proxy` ports configurable (reviewer choice Q1: B). Then deploy again.
