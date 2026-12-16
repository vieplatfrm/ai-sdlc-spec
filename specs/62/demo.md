---
artifact: demo-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  requirements.md: e5a7dbbbe976867e962aada9b4c366a3ea6df548
  deployment.md: dde15f86d09ff8be8aad81ec0fded0d67f871c71
  quality-report.md: c3078ca6549408b48704e4a31468c7b47b4546b4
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
REWORK. The Result in `deployment.md` is FAILED, so I stopped and ran no scenario.
The deploy of `abfa3ac` exited with code 1, because Docker holds the ports of `proxy` (F-07).
A person must free or change the ports. Then run the DevOps step and the demo again (Q1).

## Verdict
REWORK

## Scenarios
I sent no request to any app. The result `fail` for REQ-02 comes from the deploy record in `deployment.md`.
QE evidence in `quality-report.md` is not a demo result, and I do not count it here.

| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Compose file defines the project | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-02 | Deploy starts all services | fail | `deployment.md`: the deploy command exited with code 1, and `proxy` stayed in state `Created`. I did not run this scenario (step 1). |
| REQ-03 | A failed step stops the deploy | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-04 | An app that is not healthy fails the deploy | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-05 | Deploy tags images with the commit | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-06 | Deploy again keeps the products | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-07 | Host file is optional | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-08 | Only the proxy ports are open | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-09 | The app starts again after it exits | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-10 | Health check answers | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-11 | Smoke command runs all checks | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-12 | Smoke command reports a failed check | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-13 | Smoke command is short | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-14 | Smoke file has no package dependency | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-15 | Certificate trust depends on the host name | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-16 | The thin page loads with no shop feature | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-17 | The thin page loads with no shop feature | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-18 | Daily backup has no orders | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-19 | Old copies are deleted | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-20 | No secret values | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |
| REQ-21 | No outside connections | not run | The deploy of `abfa3ac` FAILED. I did not run this scenario (step 1). |

## Findings
F-07 is the only open finding. Its cause is the state of the `demo` host, so it needs a person and not a code task.
F-01 to F-05 are from earlier demos and stay closed. F-07 replaces F-06. F-06 is closed as replaced, and not as proven.

| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| F-01 | bug | REQ-08 | major | `proxy` published 7556 and 8556, not 80 and 443. PR #104 changed REQ-08 to permit ports that the host file sets. | closed |
| F-02 | bug | REQ-20 | major | No secret scan ran in an earlier demo. Fixed by T-13. | closed |
| F-03 | bug | REQ-21 | major | No test could see outgoing connections of `proxy` in an earlier demo. Fixed by T-14. | closed |
| F-04 | bug | REQ-08 | major | Closed by owner delegation for `019e23f` on Docker. It is not evidence for `abfa3ac`. | closed |
| F-05 | bug | REQ-16 | blocker | An earlier demo could not request the thin page or `/health`. A later demo requested both, on `628dc9f`. | closed |
| F-06 | bug | REQ-02 | major | No demo proof existed for 18 REQ on `628dc9f`. Replaced by F-07: no demo proof exists for any REQ on `abfa3ac`. | closed |
| F-07 | bug | REQ-02 | major | The deploy of `abfa3ac` exited with code 1. `proxy` did not start, because the Docker project `shoplite` (`019e23f`) holds host ports 6567 and 8567. No scenario can run on the deployed version. | open |

## Risks
- Smoke printed 5 `PASS` lines while `019e23f` answered. Smoke does not compare the served commit with the deployed commit. Do not use a smoke pass as proof of a deploy.
- PBI #62 records the cutover (T-18.5) as done. `deployment.md` saw the Docker containers up. Find what started them again, or the failure can come back.
- A request to 6567 or 8567 can reach `019e23f`. Confirm the served commit before the next demo.
- The QE PASS uses runs from before this state. It does not prove that `demo` serves `abfa3ac`.

### Q1. How does `abfa3ac` get to a state that the demo can check?
Why it matters: No scenario can run until `proxy` of `abfa3ac` serves. This is the same choice as deployment Q1.

| Option | Result | Cost |
|---|---|---|
| A. A person stops the Docker project `shoplite`, with no `-v`. Then DevOps and the demo run again | Completes the cutover (T-18.5). `proxy` can use 6567 and 8567 | The old app is down until the next deploy passes. The demo role must be able to call 8567 |
| B. A person sets 8080 and 8443 in `demo.env`. Then DevOps and the demo run again | Matches the demo URL `https://localhost:8443`. Docker stays up | 2 apps run on the host, and the cutover stays open |

Default used: A
Why the default: It matches the default of deployment Q1, and only one app then answers on the host.
Reviewer action: choose A or B
