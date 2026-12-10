---
artifact: deployment
pbi: 62
status: approved
harness_version: 1.20.0
template_version: 1.1.0
upstream:
  quality-report.md: 90317f158b3d8e5479486d9e8d63e7da4ac594b4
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
I deployed commit bda3977 to the demo host. The deploy failed: `proxy` could not bind port 80.
All 5 smoke checks failed. A person must set `HTTP_PORT` and `HTTPS_PORT`, then run the deploy again.

## Result
FAILED

## Environment
| Item | Value |
|---|---|
| Name | demo |
| URL | https://localhost:8443 after T-09.1 and T-09.2. Not reachable now |
| Version | bda3977fbf7cc45a5f80de4b8ab17d7f89009eaa |
| Deployed at | 2026-12-10T10:58Z (failed attempt) |

## Deployment requests
| ID | Kind | Name | Status | Evidence |
|---|---|---|---|---|
| T-03.1 | resource | Outgoing HTTPS for the image build | done | The images `shoplite-app:bda3977` and `shoplite-proxy:bda3977` were built. Some layers came from the cache. |
| T-05.1 | config | `SITE_ADDRESS` in `~/.config/shoplite/demo.env` | declined | The value is optional. The demo uses `localhost` (architecture Q1: A). |
| T-05.2 | resource | Host ports 80 and 443 | declined | T-09.1 and T-09.2 replace this request. Another service holds port 80. Keep port 3000 closed. |
| T-05.3 | resource | Docker Engine with Docker Compose v2 | done | Compose built the images and started `app`. |
| T-06.1 | resource | `git` and Docker Compose v2 on the `PATH` | done | `deploy.sh` ran `git` and `docker compose`. |
| T-06.2 | config | `~/.config/shoplite/demo.env` | pending-person | A person must create or change this file with the values of T-09.1 and T-09.2. |
| T-08.1 | resource | `gitleaks` binary on the host | pending-person | A person must install `gitleaks`. The quality report says it is missing (D-03). |
| T-09.1 | config | `HTTP_PORT` | pending-person | Set `HTTP_PORT=8080` in `~/.config/shoplite/demo.env`. The deploy still used port 80. |
| T-09.2 | config | `HTTPS_PORT` | pending-person | Set `HTTPS_PORT=8443` in `~/.config/shoplite/demo.env`. |
| T-11.1 | resource | `sudo` right to run `kill -9` | pending-person | A person must run `sudo -v` before the TC-57 test. The deploy does not need it. |

## Smoke
| Check | Result | Evidence |
|---|---|---|
| health | fail | `node src/deploy/smoke.js` (exit 1): status 404 |
| products | fail | Status 404 |
| cart page | fail | Status 404 |
| redirect | fail | Status 404, location undefined |
| thin page | fail | Status 404 |

## Risks
- The demo is down. `app` is healthy, but `proxy` and `backup` are in state `Created`. No backup copy is made.
- The 404 answers do not come from ShopLite, because `proxy` is not running. The smoke command used the default ports.
- After T-09.1 and T-09.2, expect `products` to fail with `no item list` (D-01). A developer must fix `smoke.js`.
- The quality report is FAIL (D-01 to D-09). A new deploy does not close these defects.
- REQ-08 names ports 80 and 443. It is not true word for word with other ports (plan Q3, quality report Q1).
- A rollback to a commit before T-09 fails on this host, because that commit needs ports 80 and 443.
