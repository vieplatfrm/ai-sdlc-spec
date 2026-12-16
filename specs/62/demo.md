---
artifact: demo-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  requirements.md: e5a7dbbbe976867e962aada9b4c366a3ea6df548
  deployment.md: 5505dfa648742fac46bdba1ff8122d386499c39e
  quality-report.md: b77532fbd22a84466731094b3fb1c61dfd564478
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
REWORK. I ran 0 scenarios on `7c2453b`, because the harness blocks network access from this role to `localhost` (F-05).
QE reports the verdict FAIL with the major defect D-14, and DevOps reports that D-14 is live. I did not observe D-14.
The earlier acceptance was for `019e23f` on Docker. It does not apply to this Podman deploy.

## Verdict
REWORK

## Scenarios
`deployment.md` says DEPLOYED at `https://localhost:8443`. I sent 1 command to request `/health` and `/foundation` there, and `/foundation` on port 8080.
The harness blocked the command before it ran: `network access to localhost is blocked. Allowed: api.anthropic.com`. I did not try another route.
"not run" means that I did not see the behavior. The evidence column cites QE or DevOps. It is not a demo result.

| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Compose file defines the project | not run | QE: local pass, TC-44 with `podman compose`. |
| REQ-02 | Deploy starts all services | not run | DevOps: deploy of `7c2453b` and smoke pass. QE: no live test (D-10). |
| REQ-03 | A failed step stops the deploy | not run | QE: local pass, with a failed Podman build. |
| REQ-04 | An app that is not healthy fails the deploy | not run | QE: unit pass. TC-46 skipped (D-10). |
| REQ-05 | Deploy tags images with the commit | not run | DevOps: both images have the tag `7c2453b`. QE: TC-53 no run (D-07). |
| REQ-06 | Deploy again keeps the products | not run | QE: unit pass. TC-54 no run (D-07). |
| REQ-07 | Host file is optional | not run | QE: unit pass. TC-55 no run (D-07). |
| REQ-08 | Only the proxy ports are open | not run | QE: fail, cites D-14. TC-56 both parts not run (D-02, D-10). |
| REQ-09 | The app starts again after it exits | not run | QE: TC-18 pass. TC-57 and TC-58 skipped (D-10). |
| REQ-10 | Health check answers | not run | DevOps: smoke check `health` pass. The record gives no response time. |
| REQ-11 | Smoke command runs all checks | not run | DevOps: 5 of 5 checks pass on `7c2453b`, exit 0. |
| REQ-12 | Smoke command reports a failed check | not run | QE: local pass. TC-60 (live) not run. |
| REQ-13 | Smoke command is short | not run | QE: unit pass. TC-61 (live) no run. |
| REQ-14 | Smoke file has no package dependency | not run | QE: TC-26 and TC-27, local pass. |
| REQ-15 | Certificate trust depends on the host name | not run | QE: local pass with a real TLS server. TC-62 not run (D-15). |
| REQ-16 | The thin page loads with no shop feature | not run | DevOps: smoke check `thin page` pass. QE: TC-63 not run (D-07). |
| REQ-17 | The thin page loads with no shop feature | not run | QE: TC-33, local pass. |
| REQ-18 | Daily backup has no orders | not run | QE: local pass. TC-51 not run on Podman (D-05, D-07). |
| REQ-19 | Old copies are deleted | not run | QE: TC-39 to TC-41, local pass. |
| REQ-20 | No secret values | not run | QE: TC-42 and TC-78 pass. TC-48 and TC-64 skipped (D-10). |
| REQ-21 | No outside connections | not run | QE: TC-43 and TC-79 pass. TC-65 and TC-66 skipped (D-10). |

## Findings
I observed no behavior of the app. F-05 is a missing proof and not an observed app defect. Do not create a code task for F-05.
F-01 to F-04 are from earlier demos on Docker. They stay closed. The closure of F-04 is not evidence for `7c2453b`.

| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| F-01 | bug | REQ-08 | major | `proxy` published 7556 and 8556, not 80 and 443. PR #104 changed REQ-08 to permit ports that the host file sets. | closed |
| F-02 | bug | REQ-20 | major | No secret scan ran in an earlier demo. Fixed by T-13. | closed |
| F-03 | bug | REQ-21 | major | No test could see outgoing connections of `proxy` in an earlier demo. Fixed by T-14. | closed |
| F-04 | bug | REQ-08 | major | Closed by owner delegation for `019e23f` on Docker, with a port check from a separate network namespace. | closed |
| F-05 | bug | REQ-16 | blocker | No demo proof exists for `7c2453b`. The harness blocked the request for the thin page and `/health` on the deployed URL. All 21 REQ are "not run". | open |

## Risks
- DevOps reports D-14 as live on `0.0.0.0:8080` and `0.0.0.0:8443`: 1 client can lock out all users. Quality report Q1 holds the choice of the fix. Deployment Q1 holds the choice to keep the deploy up.
- No REQ states the per-client rate limit of TH-04. QE files D-14 under REQ-08, but the text of REQ-08 covers only the open ports. A scenario run of REQ-08 alone can pass while D-14 is open.
- The cutover (T-18.5) is pending. Docker still serves `019e23f` on 7556 and 8556. A test on those ports is not a test of `7c2453b`.
- A full E2E run stops the Podman demo (TC-46). Deploy again before a person runs the demo scenarios.

### Q1. How does `7c2453b` get its demo observations?
Why it matters: This role cannot reach `localhost`, so another run with the same policy also gives 0 observations.

| Option | Result | Cost |
|---|---|---|
| A. Keep REWORK. After the D-14 fix is deployed, a person does the cutover and runs the live scenarios | The proof is for the commit that viewers will get | Manual work on 2 hosts. Then a new QE run and a new demo |
| B. Allow `localhost:8080` and `localhost:8443` for the demo role | The agent observes the HTTP scenarios itself | A policy change. Host commands and the other-host check stay manual |
| C. Accept DevOps and QE evidence at the gate | No more runs | No independent demo, while QE says FAIL and D-14 is open |

Default used: A
Why the default: D-14 needs a fix and a new deploy in any case, and A needs no policy change.
Reviewer action: choose A, B or C
