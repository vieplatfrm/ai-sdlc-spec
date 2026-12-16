---
artifact: deployment
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  quality-report.md: b77532fbd22a84466731094b3fb1c61dfd564478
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
I deployed commit `7c2453b` to the `demo` host on rootless Podman. The deploy and all 5 smoke checks passed.
The quality verdict is still FAIL, and the major defect D-14 is now live: 1 client can lock out all users (Q1).
Nobody did the cutover (T-18.5). Docker still runs the old commit `019e23f` on ports 7556 and 8556.

## Result
DEPLOYED

## Environment
| Item | Value |
|---|---|
| Name | demo |
| URL | https://localhost:8443 (host ports 8080 for HTTP and 8443 for HTTPS) |
| Version | 7c2453bf0339d6c41f4db48489d0287388133704 (head of `develop`, the integration branch. See Risks for `main`) |
| Deployed at | 2026-12-16T11:33Z |

## Deployment requests
| ID | Kind | Name | Status | Evidence |
|---|---|---|---|---|
| T-03.1 | resource | Outgoing HTTPS for the image build | done | Both images built with tag `7c2453b`. The build used cached layers, so this run does not prove each download. |
| T-05.1 | config | `SITE_ADDRESS` in `~/.config/shoplite/demo.env` | declined | The value is optional, and smoke passes with no action from me. I did not open or change the file. |
| T-05.2 | resource | Host ports 80 and 443 | declined | Replaced by T-16.2. Rootless Podman cannot publish ports below 1024. |
| T-05.3 | resource | Docker Engine with Docker Compose v2 | declined | Replaced by T-18.1 and T-18.2. The deploy uses Podman. |
| T-06.1 | resource | `git` and Docker Compose v2 on the `PATH` | done | `deploy.sh` ran `git`. T-18.1 replaces the Docker part. |
| T-06.2 | config | `~/.config/shoplite/demo.env` | done | The file is optional. I did not open or change it. `deploy.sh` and `smoke.js` read it themselves. |
| T-08.1 | resource | `gitleaks` binary on the host | done | `command -v gitleaks` finds the binary in `~/.local/bin`. I did not install it. |
| T-09.1 | config | `HTTP_PORT` | done | `podman port shoplite-proxy-1`: HTTP is on host port 8080, as the dev note asks. |
| T-09.2 | config | `HTTPS_PORT` | done | `podman port shoplite-proxy-1`: HTTPS is on host port 8443, as the dev note asks. |
| T-11.1 | resource | `sudo` right to run `kill -9` | declined | Replaced by T-19. TC-57 now uses `podman unshare` and needs no `sudo` (D-08). |
| T-13.1 | resource | `gitleaks` binary on the `PATH` of the test user | done | Same binary as T-08.1. I did not run TC-64. |
| T-16.1 | config | `HTTP_PORT`, `HTTPS_PORT` in `~/.config/shoplite/demo.env` | done | `proxy` got 8080 and 8443. I did not open the file, so I do not know if they come from the file or the defaults. |
| T-16.2 | resource | Free host ports for `proxy` | done | `ss -ltn` before the deploy showed no listener on 8080 or 8443. Compose published both. |
| T-18.1 | resource | Rootless Podman 4.9 or later | done | `podman --version`: 4.9.3. |
| T-18.2 | resource | Compose provider in a system-wide path | done | `podman compose` used `/usr/libexec/docker/cli-plugins/docker-compose`. |
| T-18.3 | resource | systemd user session with `podman.socket` | done | `deploy.sh` passed its `systemctl --user start podman.socket` step. `systemctl --user is-system-running` reports `degraded`. |
| T-18.4 | config | `HTTP_PORT`, `HTTPS_PORT` in `demo.env` | done | The published ports 8080 and 8443 were free and are above 1024. |
| T-18.5 | migration | Cutover from Docker (plan Q5) | pending-person | A person must stop the Docker project `shoplite` on the `demo` host, with no `-v`. `docker ps` after the deploy shows its 3 containers up on 7556 and 8556. I did not stop them. |

## Smoke
Smoke ran at 2026-12-16T11:33:39Z, directly after the deploy. It uses the same port rule as Compose. `proxy` of `7c2453b` holds 8080 and 8443.

| Check | Result | Evidence |
|---|---|---|
| health | pass | `node src/deploy/smoke.js`: `PASS health` |
| products | pass | `node src/deploy/smoke.js`: `PASS products` |
| cart page | pass | `node src/deploy/smoke.js`: `PASS cart page` |
| redirect | pass | `node src/deploy/smoke.js`: `PASS redirect` |
| thin page | pass | `node src/deploy/smoke.js`: `PASS thin page`. Exit 0 |

## Risks
- D-14 is live, although the deploy did not need the cutover. Smoke does not test it, and the quality verdict stays FAIL. See Q1.
- The old app still answers on 8556. Test `7c2453b` only on 8443. I ran no E2E test and no port check from another host (D-02, D-10).
- The Podman volumes are new (plan Q5). The first `backup` copy can have 0 products (D-05). Services do not start again after a reboot or the last logout.
- `main` has only the initial commit (`5173cba`), so deploy from `develop`. To undo, a person stops the Podman project `shoplite`, with no `-v`.

### Q1. Does the Podman deploy stay up while D-14 is open?
Why it matters: `proxy` listens on `0.0.0.0:8080` and `0.0.0.0:8443`. 1 client that reaches these ports can lock out all users.

| Option | Result | Cost |
|---|---|---|
| A. Keep it up. Do not give the URL to viewers before the fix is deployed | QE can run live tests now | A client on the network can cause the lock-out. Live results can become invalid after the fix |
| B. A person stops the Podman project, with no `-v`, until the fix merges | D-14 is not live. Docker still serves `019e23f` | No live test on Podman before the fix |
| C. A person blocks 8080 and 8443 from other hosts until the fix is deployed | Only the `demo` host reaches the app | Firewall work. TC-56 part 2 must wait |

Default used: A
Why the default: It changes nothing on the host, the data is made up, and each option stays open to a person.
Reviewer action: choose A, B or C
