---
artifact: deployment
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  quality-report.md: 055a46b4fcba8c1bcda3f509f14929257a0fcce3
  project:architecture.md: 1df60e723a2ec31a71aae32dfc6600cf3b1c2193
decisions: {}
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
I deployed commit `019e23f` to the `demo` host. The deploy passed and all 5 smoke checks passed.
The quality report verdict is FAIL: nobody ran the port check from another host (REQ-08, D-02). This deploy does not change that verdict.

## Result
DEPLOYED

## Environment
| Item | Value |
|---|---|
| Name | demo |
| URL | https://localhost:8556 (host ports 7556 for HTTP and 8556 for HTTPS) |
| Version | 019e23fa2a5cf95c77d8c1147942467ccda4c2f1 (head of `develop`, the integration branch. See Risks for `main`) |
| Deployed at | 2026-12-16T01:52Z |

## Deployment requests
| ID | Kind | Name | Status | Evidence |
|---|---|---|---|---|
| T-03.1 | resource | Outgoing HTTPS for the image build | done | The build of `shoplite-app:019e23f` and `shoplite-proxy:019e23f` passed. It used cached layers, so this run does not prove each download. |
| T-05.1 | config | `SITE_ADDRESS` in `~/.config/shoplite/demo.env` | declined | The value is optional. The smoke checks pass on `localhost`. I did not read or change the file. |
| T-05.2 | resource | Host ports 80 and 443 | declined | Another container holds 80 and 443. T-09.1 and T-09.2 replace this request, and REQ-08 permits the moved ports. |
| T-05.3 | resource | Docker Engine with Docker Compose v2 | done | Compose built the images and started 3 services at `019e23f`. `app` is healthy. |
| T-06.1 | resource | `git` and Docker Compose v2 on the `PATH` | done | `deploy.sh` ran `git` and `docker compose`. Exit 0. |
| T-06.2 | config | `~/.config/shoplite/demo.env` | done | The file is optional. I did not open or change it. `deploy.sh` and `smoke.js` read it themselves. |
| T-08.1 | resource | `gitleaks` binary on the host | done | `command -v gitleaks` finds the binary in `~/.local/bin`. I did not install it. |
| T-09.1 | config | `HTTP_PORT` | done | `docker ps`: `proxy` publishes HTTP on host port 7556. The dev note asked for 8080. REQ-08 permits configurable ports. I did not change the value. |
| T-09.2 | config | `HTTPS_PORT` | done | `docker ps`: `proxy` publishes HTTPS on host port 8556. The dev note asked for 8443. REQ-08 permits configurable ports. I did not change the value. |
| T-11.1 | resource | `sudo` right to run `kill -9` | pending-person | A person must run `sudo -v` on the `demo` host before the TC-57 test. The deploy does not need it. |
| T-13.1 | resource | `gitleaks` binary on the `PATH` of the test user | done | Same binary as T-08.1. It is on the `PATH` of the user of this run. I did not run TC-64. |

## Smoke
| Check | Result | Evidence |
|---|---|---|
| health | pass | `node src/deploy/smoke.js`: `PASS health` |
| products | pass | `node src/deploy/smoke.js`: `PASS products` |
| cart page | pass | `node src/deploy/smoke.js`: `PASS cart page` |
| redirect | pass | `node src/deploy/smoke.js`: `PASS redirect` |
| thin page | pass | `node src/deploy/smoke.js`: `PASS thin page`. Exit 0 |

## Risks
- REQ-08 has no proof from outside the host (TC-56 part 2, D-02). A person must run the check in quality report Q1.
- The code repo branch `main` has only the initial commit (`5173cba`). I deployed `develop`, where all task PRs are merged. A deploy from `main` does not give this app.
- The quality report ran its live tests on images `e827aab`. No live test except the 5 smoke checks ran on the `019e23f` images. `src/` is the same in both commits.
- The deploy recreated the 3 `shoplite` services. The seed step was skipped, because the catalog has data.
- A rollback to a commit before T-09 fails on a host with moved ports.
- The first `backup` copy on a new host can be empty (D-05).
