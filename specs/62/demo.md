---
artifact: demo-report
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  requirements.md: e5a7dbbbe976867e962aada9b4c366a3ea6df548
  deployment.md: d0c1b8b1fce11c3e7c8688ddd96e779c52177d94
  quality-report.md: 6c7e2047ab32a406ec3227b2932664613637253c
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
REWORK. On `628dc9f`, 3 of 21 REQ pass on the deployed app, 0 fail and 18 are not run.
I saw no app defect. The thin page loads over HTTPS and `/health` answers in about 11 ms.
The open finding is the missing live proof for the 18 REQ (F-06, Q1).

## Verdict
REWORK

## Scenarios
I used `https://localhost:8443` and `http://localhost:8080` at 2026-12-16T12:38Z. `podman ps` shows that these ports belong to the `628dc9f` containers.
I sent only read requests and read the Podman state. I did not deploy, stop a service or change data.
"not run" means that I did not run the full scenario. "Saw" is a partial observation. "QE" is cited evidence and not a demo result.

| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Compose file defines the project | not run | Saw 3 running services: `proxy`, `app`, `backup`. I did not run `config` on the file. QE: TC-44 pass. |
| REQ-02 | Deploy starts all services | not run | Saw 3 services up and `app` healthy. I did not see the deploy command or its exit code. |
| REQ-03 | A failed step stops the deploy | not run | Needs a failed deploy. QE: TC-45 pass. |
| REQ-04 | An app that is not healthy fails the deploy | not run | Needs a failed deploy. QE: TC-46 no result (D-10). |
| REQ-05 | Deploy tags images with the commit | not run | Saw both images and all 3 containers with tag `628dc9f`. I did not see the printed commit ID. |
| REQ-06 | Deploy again keeps the products | not run | Needs 2 deploys. QE: unit pass, TC-54 no run (D-07). |
| REQ-07 | Host file is optional | not run | Needs 2 deploys and a host file. QE: unit pass, TC-55 no run (D-07). |
| REQ-08 | Only the proxy ports are open | not run | Saw that only `proxy` publishes, on 8080 and 8443. No client on another host (D-02). |
| REQ-09 | The app starts again after it exits | not run | Needs an exit of the live `app`. QE: TC-57 and TC-58 no result (D-10). |
| REQ-10 | Health check answers | pass | 6 of 6 `GET /health` gave 200, each in 0.012 s or less. First body: `{"status":"ok"}`. |
| REQ-11 | Smoke command runs all checks | not run | Saw 200 on `/health`, `/products`, `/cart`, `/foundation` and a 308 to HTTPS. I did not run `smoke.js`. DevOps: 5 of 5 checks pass. |
| REQ-12 | Smoke command reports a failed check | not run | Needs 0 products. QE: local pass, TC-60 no run. |
| REQ-13 | Smoke command is short | not run | I did not run or time `smoke.js`. QE: TC-61 no run (D-07). |
| REQ-14 | Smoke file has no package dependency | not run | A check of the code and not of the deployed app. QE: TC-26 pass. |
| REQ-15 | Certificate trust depends on the host name | not run | I did not run `smoke.js` against the 2 host names. QE: local pass, TC-62 no run. |
| REQ-16 | The thin page loads with no shop feature | pass | `GET /foundation`: 200 over HTTPS. The page shows "ShopLite" as its 1 link, to `/products`. `/products` gave 200. |
| REQ-17 | The thin page loads with no shop feature | pass | I read the full HTML of `/foundation` (504 bytes). It has 0 checkout, payment or order elements. |
| REQ-18 | Daily backup has no orders | not run | Saw `backup` up. Needs seeded orders and a backup run. QE: local pass. |
| REQ-19 | Old copies are deleted | not run | Needs 8 daily copies. QE: local pass. |
| REQ-20 | No secret values | not run | I ran no scan of the repo, images or logs. QE: TC-48 and TC-64 no result (D-10). |
| REQ-21 | No outside connections | not run | I recorded no outgoing connections. QE: TC-65 and TC-66 no result (D-10). |

## Findings
F-06 is a missing proof and not an observed app defect. Do not create a code task for F-06.
F-01 to F-04 are from earlier demos on Docker and stay closed.

| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| F-01 | bug | REQ-08 | major | `proxy` published 7556 and 8556, not 80 and 443. PR #104 changed REQ-08 to permit ports that the host file sets. | closed |
| F-02 | bug | REQ-20 | major | No secret scan ran in an earlier demo. Fixed by T-13. | closed |
| F-03 | bug | REQ-21 | major | No test could see outgoing connections of `proxy` in an earlier demo. Fixed by T-14. | closed |
| F-04 | bug | REQ-08 | major | Closed by owner delegation for `019e23f` on Docker. It is not evidence for `628dc9f`. | closed |
| F-05 | bug | REQ-16 | blocker | The previous demo could not request the thin page or `/health`. This demo requested both, on `628dc9f`. | closed |
| F-06 | bug | REQ-02 | major | No demo proof exists for 18 REQ on `628dc9f`: REQ-01 to REQ-09, REQ-11 to REQ-15 and REQ-18 to REQ-21. | open |

## Risks
- I did not test the D-14 fix on `demo`. One client can lock out all users if the fix fails there. Deployment Q1 holds the choice of when viewers get the URL.
- No REQ states the per-client rate limit of TH-04. A pass of the REQ-08 scenario does not prove the D-14 fix.
- `curl` ran with `-k`. These observations do not prove anything about the certificate.
- The cutover (T-18.5) is pending. A test on 7556 or 8556 is not a test of `628dc9f`.
- A full E2E run stops the Podman demo (TC-46). Deploy again after it.

### Q1. How do the 18 REQ that are not run get their proof?
Why it matters: Most of them need a deploy, a fault, host files or a second host. Another demo run of the same kind gives the same REWORK.

| Option | Result | Cost |
|---|---|---|
| A. A person does plan Rework round 4. Then QE and the demo run again | Live proof for `628dc9f`, with no policy change | Manual work on 2 hosts. The E2E run stops the demo for a time |
| B. Allow an agent run to deploy and run the E2E tests on `demo`. A person does the 2-host cases | Less manual work | A policy change. An agent can stop the live project |
| C. Accept QE evidence and this partial demo at the gate | No more runs | QE says FAIL. D-02 and D-10 stay open, and a person must own that risk |

Default used: A
Why the default: It matches the default of quality report Q1, so 1 round of manual work serves QE and the demo.
Reviewer action: choose A, B or C
