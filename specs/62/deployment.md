---
artifact: deployment
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  quality-report.md: 03bb631c90831dd00181872166a0867d92c1c738
  project:architecture.md: 0cc7ec28a5a487bb05608935f6cfeaa32afdb609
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
I deployed commit d2f13e2 to the demo host. The deploy passed and all 5 smoke checks passed.
The quality report verdict is FAIL (REQ-08, REQ-20, REQ-21). This deploy does not change that verdict.

## Result
DEPLOYED

## Environment
| Item | Value |
|---|---|
| Name | demo |
| URL | https://localhost:8556 (host ports 7556 for HTTP and 8556 for HTTPS) |
| Version | d2f13e2e256df157a18b2beceee72e4815c55e59 |
| Deployed at | 2026-12-15T15:11Z |

## Deployment requests
| ID | Kind | Name | Status | Evidence |
|---|---|---|---|---|
| T-03.1 | resource | Outgoing HTTPS for the image build | done | The images `shoplite-app:d2f13e2` and `shoplite-proxy:d2f13e2` were built. |
| T-05.1 | config | `SITE_ADDRESS` in `~/.config/shoplite/demo.env` | declined | The value is optional. The demo uses `localhost` (architecture Q1: A). |
| T-05.2 | resource | Host ports 80 and 443 | declined | T-09.1 and T-09.2 replace this request. `proxy` uses other host ports. Port 3000 is not published. |
| T-05.3 | resource | Docker Engine with Docker Compose v2 | done | Compose built the images and started 3 services. `app` is healthy. |
| T-06.1 | resource | `git` and Docker Compose v2 on the `PATH` | done | `deploy.sh` ran `git` and `docker compose`. Exit 0. |
| T-06.2 | config | `~/.config/shoplite/demo.env` | done | The file exists on the host. I did not read it. `deploy.sh` used it. |
| T-08.1 | resource | `gitleaks` binary on the host | pending-person | `gitleaks` is not on the `PATH`. A person must install it (D-03). |
| T-09.1 | config | `HTTP_PORT` | done | `proxy` publishes HTTP on host port 7556. A person must confirm it is the wanted value. |
| T-09.2 | config | `HTTPS_PORT` | done | `proxy` publishes HTTPS on host port 8556. A person must confirm it is the wanted value. |
| T-11.1 | resource | `sudo` right to run `kill -9` | pending-person | A person must run `sudo -v` before the TC-57 test. The deploy does not need it. |

## Smoke
| Check | Result | Evidence |
|---|---|---|
| health | pass | `node src/deploy/smoke.js`: PASS health |
| products | pass | `node src/deploy/smoke.js`: PASS products |
| cart page | pass | `node src/deploy/smoke.js`: PASS cart page |
| redirect | pass | `node src/deploy/smoke.js`: PASS redirect |
| thin page | pass | `node src/deploy/smoke.js`: PASS thin page. Exit 0 |

## Risks
- The quality report verdict is FAIL: REQ-08, REQ-20 and REQ-21 fail (D-02, D-03, D-04).
- The smoke command ran with the default base URL. Smoke read the host ports from its environment. I did not check this further.
- The deploy recreated the `shoplite` services. The data volume stayed.
- A rollback to a commit before T-09 fails on a host with moved ports.
- The first `backup` copy on a new host can be empty (D-05).
