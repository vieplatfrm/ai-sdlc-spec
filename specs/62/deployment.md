---
artifact: deployment
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  quality-report.md: 6c7e2047ab32a406ec3227b2932664613637253c
  project:architecture.md: d1141a6e9d1e9f026c2a8f4839b789c7378dbcbc
decisions:
  Q1: A (default)
template: deployment
section_lines:
  Deployment requests: 40
  Smoke: 20
no_na:
  - Summary
  - Result
  - Environment
---

# Deployment: Foundation: deployment base

## Summary
I deployed commit `628dc9f`, with the fix for D-14, to the `demo` host on rootless Podman. The deploy and all 5 smoke checks passed.
The quality verdict is still FAIL until a person runs the live tests. Keep the URL from viewers until the 2-host check passes (Q1).
Nobody did the cutover (T-18.5). Docker still serves the old commit `019e23f` on ports 7556 and 8556.

## Result
DEPLOYED

## Environment
| Item | Value |
|---|---|
| Name | demo |
| URL | https://localhost:8443 (host ports 8080 for HTTP and 8443 for HTTPS) |
| Version | 628dc9f (head of `develop`, the integration branch. See Risks for `main`) |
| Deployed at | 2026-12-16T12:35Z |

## Deployment requests
| ID | Kind | Name | Status | Evidence |
|---|---|---|---|---|
| T-03.1 | resource | Outgoing HTTPS for the image build | done | Both images built with tag `628dc9f`. The download steps used cached layers, so this run does not prove each download. |
| T-05.1 | config | `SITE_ADDRESS` in `~/.config/shoplite/demo.env` | declined | The value is optional. `deploy.sh` reported that the file does not exist. I set no value. |
| T-05.2 | resource | Host ports 80 and 443 | declined | Replaced by T-16.2. Rootless Podman cannot publish ports below 1024. |
| T-05.3 | resource | Docker Engine with Docker Compose v2 | declined | Replaced by T-18.1 and T-18.2. The deploy uses Podman. |
| T-06.1 | resource | `git` and Docker Compose v2 on the `PATH` | done | `deploy.sh` ran `git`. T-18.1 replaces the Docker part. |
| T-06.2 | config | `~/.config/shoplite/demo.env` | done | The file is optional and does not exist. `deploy.sh` used the default values. |
| T-08.1 | resource | `gitleaks` binary on the host | done | `command -v gitleaks` finds the binary in `~/.local/bin`. |
| T-09.1 | config | `HTTP_PORT` | done | No host file is necessary: the default is 8080. `podman port shoplite-proxy-1` shows 8080. |
| T-09.2 | config | `HTTPS_PORT` | done | No host file is necessary: the default is 8443. `podman port shoplite-proxy-1` shows 8443. |
| T-11.1 | resource | `sudo` right to run `kill -9` | declined | Replaced by T-19. TC-57 now uses `podman unshare` and needs no `sudo` (D-08). |
| T-13.1 | resource | `gitleaks` binary on the `PATH` of the test user | done | Same binary as T-08.1. I did not run TC-64. |
| T-16.1 | config | `HTTP_PORT`, `HTTPS_PORT` in `~/.config/shoplite/demo.env` | done | I checked the result: with no host file, `proxy` publishes the defaults 8080 and 8443. |
| T-16.2 | resource | Free host ports for `proxy` | done | Before the deploy, only the previous Podman `proxy` published 8080 and 8443. Compose replaced it and published both. |
| T-18.1 | resource | Rootless Podman 4.9 or later | done | `podman --version`: 4.9.3. |
| T-18.2 | resource | Compose provider in a system-wide path | done | `podman compose` used `/usr/libexec/docker/cli-plugins/docker-compose`. |
| T-18.3 | resource | systemd user session with `podman.socket` | done | `deploy.sh` passed its `systemctl --user start podman.socket` step. `systemctl --user is-system-running` reports `degraded`. |
| T-18.4 | config | `HTTP_PORT`, `HTTPS_PORT` in `demo.env` | done | No host file exists. The defaults 8080 and 8443 are above 1024, and Compose published both. |
| T-18.5 | migration | Cutover from Docker (plan Q5) | pending-person | A person must stop the Docker project `shoplite` on the `demo` host, with no `-v`. `docker ps` after the deploy shows its 3 containers up. The plan puts this step before the deploy. I did not stop them. |
| T-22.1 | resource | `slirp4netns` | done | `command -v slirp4netns`: `/usr/bin/slirp4netns`. `proxy` of `628dc9f` started and is up. |
| T-22.2 | resource | Network `shoplite_edge` | pending-person | Optional cleanup, outside my deploy and smoke commands. `podman network ls` still shows it. A person can run `podman network rm shoplite_edge`. |

## Smoke
Smoke ran at 2026-12-16T12:35:07Z, directly after the deploy, against `proxy` of `628dc9f`. The command exited with code 0.

| Check | Result | Evidence |
|---|---|---|
| health | pass | `node src/deploy/smoke.js`: `PASS health` |
| products | pass | `node src/deploy/smoke.js`: `PASS products` |
| cart page | pass | `node src/deploy/smoke.js`: `PASS cart page` |
| redirect | pass | `node src/deploy/smoke.js`: `PASS redirect` |
| thin page | pass | `node src/deploy/smoke.js`: `PASS thin page` |

## Risks
- The D-14 fix is deployed, but I did not test it on `demo`. Smoke does not test the rate limit. QE saw TC-84 pass outside `demo`.
- I ran no E2E test and no check from another host (D-02, D-10). The E2E run stops the project, so deploy again after it.
- The old app answers on 7556 and 8556 until the cutover. Test `628dc9f` only on 8080 and 8443.
- Services do not start again after a reboot or the last logout.
- `main` has only the initial commit (`5173cba`), so deploy from `develop`. To undo, check out `7c2453b` and run the deploy command. That brings D-14 back.

### Q1. When can viewers get the URL of `628dc9f`?
Why it matters: The plan held the URL back until T-22 was deployed. T-22 is now deployed, but no test on `demo` proves the fix.

| Option | Result | Cost |
|---|---|---|
| A. After a person checks from 2 hosts that a 429 for 1 host does not block the other | Proof of the fix before viewers come | Manual work on 2 hosts. Viewers wait |
| B. Now | Viewers can see the app today | If the fix fails on `demo`, 1 client can lock out all users. QE verdict is FAIL |
| C. After all of plan Round 4 and a QE PASS | Full proof before viewers come | The longest wait |

Default used: A
Why the default: It tests the one known risk of a lock-out, and it is already a step in plan Round 4.
Reviewer action: choose A, B or C
