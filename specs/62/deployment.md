---
artifact: deployment
pbi: 62
status: approved
harness_version: 1.19.1
template_version: 1.1.0
upstream:
  quality-report.md: 5d59dd3f117e705463e8248056ca567a11d576cf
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
I deployed commit 2988339 to the demo host. The deploy failed: `proxy` could not bind port 80.
Another service on the host uses port 80. The 5 smoke checks failed.

## Result
FAILED

## Environment
| Item | Value |
|---|---|
| Name | demo |
| URL | https://localhost (default `SITE_ADDRESS`) |
| Version | 2988339d4e9b7b666fa2e80949581945cc582731 |
| Deployed at | 2026-12-09T13:41Z |

## Deployment requests
| ID | Kind | Name | Status | Evidence |
|---|---|---|---|---|
| T-03.1 | resource | Outgoing HTTPS for the image build | done | The build step of `deploy.sh` passed. The images were built. |
| T-05.1 | config | `SITE_ADDRESS` in `~/.config/shoplite/demo.env` | declined | The setting is optional. I did not read the file. The deploy used the default `localhost`. |
| T-05.2 | resource | Host ports 80 and 443 | pending-person | Port 80 is not free: "port is already allocated". A person must free ports 80 and 443, or (reviewer choice Q1: B) a developer must move `proxy` to other ports. Keep port 3000 closed. |
| T-05.3 | resource | Docker Engine with Docker Compose v2 | done | `docker compose` built the images and started `app`. |
| T-06.1 | resource | `git` and Docker Compose v2 on the `PATH` | done | `deploy.sh` ran `git` and `docker compose`. |
| T-06.2 | config | `~/.config/shoplite/demo.env` | declined | The file is optional. I did not read host config files. The deploy used the default values. |
| T-08.1 | resource | `gitleaks` binary on the host | pending-person | A person must install `gitleaks` on the host. I did not check it. The secret scan TC-64 needs it. |

## Smoke
| Check | Result | Evidence |
|---|---|---|
| health | fail | `node src/deploy/smoke.js`: status 404 |
| products | fail | Status 404 |
| cart page | fail | Status 404 |
| redirect | fail | Status 404, location undefined |
| thin page | fail | Status 404 |

## Risks
- Another service answers on port 80 and returns 404. The smoke checks reached that service, not ShopLite.
- `app` is healthy, but `proxy` and `backup` are not running. Per reviewer choice Q1: B, a developer must move `proxy` to other ports, then run the deploy again.
- The quality report is FAIL (D-01 to D-08). This deploy is the first real run and does not close them.
- Open Question Q1: How do we continue? Options: A. A person frees ports 80 and 443 and runs the deploy again (default). B. Move `proxy` to other ports. Default used: A.
  Reviewer chose B: move `proxy` to other host ports. The ports are set in the code repo, which I cannot change. A developer must make the ports configurable and then run the deploy again.
