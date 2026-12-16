---
artifact: demo-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  requirements.md: aa5071445184e35c50d66658637ad79fad868ea1
  deployment.md: e6bba22925847f4c57491fc2fbd657e2b92ffc0f
  quality-report.md: 055a46b4fcba8c1bcda3f509f14929257a0fcce3
decisions:
  Q1: A (default)
template: demo-report
open_findings: 0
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
ACCEPTED after this report, by owner delegation. The TL wrote REWORK for F-04 and ran 0 scenarios on `019e23f`, because the harness blocks network access from this role.
F-04 was then closed with a port check from a separate network namespace on the `demo` host. See the Findings table.
A check from a second machine did not run.

## Verdict
ACCEPTED

## Scenarios
I tried to request `/health` and `/foundation` on ports 8556 and 7556. The harness answered: `network access to unknown host is blocked. Allowed: api.anthropic.com`.
"not run" means that I did not see the behavior. The evidence column cites other roles. It is not a demo result.
"Earlier" means that QE cites a run on an older commit.

| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Compose file defines the project | not run | QE: TC-01 and TC-44, local pass. |
| REQ-02 | Deploy starts all services | not run | DevOps: deploy of `019e23f`, 3 services, `app` healthy. |
| REQ-03 | A failed step stops the deploy | not run | QE: local pass, with a real failed build. |
| REQ-04 | An app that is not healthy fails the deploy | not run | QE: unit pass. TC-46 earlier (D-09, D-10). |
| REQ-05 | Deploy tags images with the commit | not run | DevOps: built both images with tag `019e23f`. |
| REQ-06 | Deploy again keeps the products | not run | QE: unit pass. TC-54 earlier (D-07). |
| REQ-07 | Host file is optional | not run | QE: unit pass. TC-55 earlier (D-07). |
| REQ-08 | Only the proxy ports are open | not run | QE: TC-56 part 1 pass on the host. Part 2, from another host, did not run (D-02). |
| REQ-09 | The app starts again after it exits | not run | QE: TC-18 pass. TC-57 and TC-58 earlier (D-08, D-10). |
| REQ-10 | Health check answers | not run | DevOps: smoke check `health` pass. The smoke record gives no response time. |
| REQ-11 | Smoke command runs all checks | not run | DevOps: 5 of 5 checks pass on `019e23f`, exit 0. |
| REQ-12 | Smoke command reports a failed check | not run | QE: local pass. TC-60 (live) not run. |
| REQ-13 | Smoke command is short | not run | QE: TC-61, 5 live runs on `e827aab`, each 0.14 s or less. |
| REQ-14 | Smoke file has no package dependency | not run | QE: TC-26 and TC-27, local pass. |
| REQ-15 | Certificate trust depends on the host name | not run | QE: TC-62 pass live on `e827aab`. |
| REQ-16 | The thin page loads with no shop feature | not run | DevOps: smoke check `thin page` pass. QE: the browser test TC-63 did not run. |
| REQ-17 | The thin page loads with no shop feature | not run | QE: TC-33, local pass. |
| REQ-18 | Daily backup has no orders | not run | QE: TC-51 found 2 daily copies on `e827aab`. First copy on a new host can be empty (D-05). |
| REQ-19 | Old copies are deleted | not run | QE: TC-39 to TC-41, local pass. |
| REQ-20 | No secret values | not run | QE: TC-48 and TC-64 live on `e827aab`, 0 findings, with exclusions. |
| REQ-21 | No outside connections | not run | QE: TC-65 and TC-66 live on `e827aab`, 0 outside addresses. Limits: D-12, TCP only. |

## Findings
I observed no wrong behavior of the app, because I observed no behavior of the app.
F-04 is a missing proof, from quality report D-02. Do not create a code task for it.

| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| F-01 | bug | REQ-08 | major | `proxy` publishes 7556 and 8556, not 80 and 443. PR #104 changed REQ-08 to permit ports that the host file sets. | closed |
| F-02 | bug | REQ-20 | major | No secret scan ran in an earlier demo. Fixed by T-13. QE ran TC-64 with 0 findings (D-03 closed). | closed |
| F-03 | bug | REQ-21 | major | No test could see outgoing connections of `proxy` in an earlier demo. Fixed by T-14. QE ran TC-66 (D-04 closed). | closed |
| F-04 | bug | REQ-08 | major | Closed by owner delegation. On 2026-12-16 `remote-ports.js` ran from a container in a separate network namespace against 192.168.10.16: 7556 and 8556 accepted, 3000 refused. It did not run from a second machine. | closed |

## Risks
- No demo observation exists for any scenario. A closed F-04 alone does not give that observation.
- Live QE tests ran on `e827aab`. QE reports the same `src/` in `019e23f`. I did not check this. Only the 5 smoke checks ran live on `019e23f`.
- The output of `remote-ports.js` does not name the client host (D-13). The person must record both host names.
- The code repo branch `main` has only the initial commit. A deploy from `main` does not give this app.
- A rollback to a commit before T-09 fails on a host with moved ports.

### Q1. How does this demo get its missing observations?
Why it matters: This role cannot reach the app, so another demo run with the same policy also gives 0 observations.

| Option | Result | Cost |
|---|---|---|
| A. Keep REWORK. A person runs TC-56 part 2 from another host and the thin page scenario in a browser | F-04 can close on a real observation, with no code task | Manual work on 2 hosts. Then a new QE run and a new demo |
| B. Allow ports 7556 and 8556 on the `demo` host for the demo role | The agent observes the HTTP scenarios itself | A policy change. Host commands and the other-host check stay manual |
| C. Accept DevOps and QE evidence, and accept D-02 as a risk at the gate | No more runs | No independent demo, and no proof of the ports from outside |

Default used: A
Why the default: Only A tests REQ-08 as written, and it needs no policy change.
Reviewer action: choose A, B or C
