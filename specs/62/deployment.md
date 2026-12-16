---
artifact: deployment
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  quality-report.md: c3078ca6549408b48704e4a31468c7b47b4546b4
  project:architecture.md: d1141a6e9d1e9f026c2a8f4839b789c7378dbcbc
decisions:
  Q1: A (default)
---

# Deployment: Foundation: deployment base

## Summary
The deploy of commit `abfa3ac` to the `demo` host FAILED. `proxy` did not start, because the old Docker project `shoplite` holds its ports 6567 and 8567.
`app` and `backup` of `abfa3ac` run, but no viewer can reach them. Docker serves the old commit `019e23f`.
Smoke printed 5 false `PASS` lines from that old app. A person must free the ports, then deploy again (Q1).

## Result
FAILED

## Environment
| Item | Value |
|---|---|
| Name | demo |
| URL | None for `abfa3ac`. `demo.env` makes `proxy` request host ports 6567 (HTTP) and 8567 (HTTPS), which serve `019e23f` |
| Version | abfa3ac (head of `develop`, the integration branch). Built, not serving |
| Deployed at | Not deployed. The deploy command exited with code 1 at 2026-12-16T15:09:33Z |

## Deployment requests
| ID | Kind | Name | Status | Evidence |
|---|---|---|---|---|
| T-03.1 | resource | Outgoing HTTPS for the image build | done | Both images built with tag `abfa3ac`. Cached layers were used, so this run does not prove each download. |
| T-05.1 | config | `SITE_ADDRESS` in `~/.config/shoplite/demo.env` | declined | The value is optional. I set no value and did not check it. |
| T-05.2 | resource | Host ports 80 and 443 | declined | Replaced by T-16.2. Rootless Podman cannot publish ports below 1024. |
| T-05.3 | resource | Docker Engine with Docker Compose v2 | declined | Replaced by T-18.1 and T-18.2. The deploy uses Podman. |
| T-06.1 | resource | `git` and Docker Compose v2 on the `PATH` | done | `deploy.sh` ran `git`. T-18.1 replaces the Docker part. |
| T-06.2 | config | `~/.config/shoplite/demo.env` | done | The file now exists, and `deploy.sh` passed it as `--env-file`. Its port values cause the failure (T-16.2). |
| T-08.1 | resource | `gitleaks` binary on the host | done | `command -v gitleaks` finds the binary in `~/.local/bin`. |
| T-09.1 | config | `HTTP_PORT` | pending-person | The task asks for 8080. `proxy` requests 6567. A person must confirm or change the value in `demo.env` (Q1). |
| T-09.2 | config | `HTTPS_PORT` | pending-person | The task asks for 8443. `proxy` requests 8567. A person must confirm or change the value in `demo.env` (Q1). |
| T-11.1 | resource | `sudo` right to run `kill -9` | declined | Replaced by T-19. TC-57 needs no `sudo`. |
| T-13.1 | resource | `gitleaks` binary on the `PATH` of the test user | done | Same binary as T-08.1. |
| T-16.1 | config | `HTTP_PORT`, `HTTPS_PORT` in `demo.env` | pending-person | I checked the requested bindings with `podman inspect`: 6567 and 8567. Both are in use (Q1). |
| T-16.2 | resource | Free host ports for `proxy` | pending-person | Not free. `shoplite-proxy-1` of the Docker project (`019e23f`) publishes 6567 and 8567. A person must free them on the `demo` host (Q1). |
| T-18.1 | resource | Rootless Podman 4.9 or later | done | `podman --version`: 4.9.3. |
| T-18.2 | resource | Compose provider in a system-wide path | done | `podman compose` used `/usr/libexec/docker/cli-plugins/docker-compose`. |
| T-18.3 | resource | systemd user session with `podman.socket` | done | `deploy.sh` passed its `systemctl --user start podman.socket` step. The session reports `degraded`. |
| T-18.4 | config | `HTTP_PORT`, `HTTPS_PORT` in `demo.env` | pending-person | Both values are 1024 or more, but neither port is free. Same action as T-16.2. |
| T-18.5 | migration | Cutover from Docker (plan Q5) | pending-person | PBI #62 records this as done, but it is not true now. `docker ps` before the deploy shows the 3 containers of `shoplite` up. A person must stop them on the `demo` host, with no `-v`. |
| T-22.1 | resource | `slirp4netns` | done | `command -v slirp4netns`: `/usr/bin/slirp4netns`. |
| T-22.2 | resource | Network `shoplite_edge` | pending-person | Optional cleanup, outside my commands. `podman network ls` still shows it. A person can run `podman network rm shoplite_edge`. |

## Smoke
`node src/deploy/smoke.js` exited with code 0 at 2026-12-16T15:09:41Z. **This run is not valid.**
Smoke reads its ports from `demo.env`, so it called 8567 and 6567. Our `proxy` was in state `Created`. The Docker `proxy` of `019e23f` held both ports.
No check ran against `abfa3ac`, so each check is `fail`.

| Check | Result | Evidence |
|---|---|---|
| health | fail | Printed `PASS health`, answered by `019e23f` |
| products | fail | Printed `PASS products`, answered by `019e23f` |
| cart page | fail | Printed `PASS cart page`, answered by `019e23f` |
| redirect | fail | Printed `PASS redirect`, answered by `019e23f` |
| thin page | fail | Printed `PASS thin page`, answered by `019e23f` |

## Risks
- The exact error: `slirp4netns while setting up port redirection: add_hostfwd: slirp_add_hostfwd failed`. `deploy.sh` stopped at `up`, so the seed step did not run.
- This run replaced the 3 Podman containers that were up before it. They ran `7014a44`, a commit that is not in the code repo, from an E2E folder `/tmp/shoplite-e2e.TqiOaG`. They served 8080 and 8443. Nothing listens on those 2 ports now. I did no rollback.
- I do not know who started the Docker project again or who created `demo.env`. Check this first, or the failure can come back.
- Smoke does not compare the served commit with the deployed commit. It can pass when the deploy failed. A Developer task must add this check. Until then, do not use smoke alone as proof, also in the demo step.
- The QE PASS uses live runs from before this state. It does not prove that `demo` serves `abfa3ac`.

### Q1. How do we free the ports for `proxy`?
Why it matters: `abfa3ac` cannot serve until its 2 host ports are free. Then run the DevOps step again.

| Option | Result | Cost |
|---|---|---|
| A. A person stops the Docker project `shoplite`, with no `-v` | Completes the cutover (T-18.5). `proxy` can use 6567 and 8567 | The old app is down until the next deploy passes |
| B. A person sets 8080 and 8443 in `demo.env` | Matches T-09 and the demo URL. Docker stays up | 2 apps run on the host, and the cutover stays open |

Default used: A
Why the default: The plan and PBI #62 already decided the cutover, and only one app then answers on the host.
Reviewer action: choose A or B
