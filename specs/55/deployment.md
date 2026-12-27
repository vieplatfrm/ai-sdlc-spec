---
artifact: deployment
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  quality-report.md: ddd81c2be3137c0fc49b548d7a361c7a1a4ae4d0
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

# Deployment: Checkout and place order

## Summary
I deployed commit bb56627 (PBI #55 and the merged code) to the demo host with Podman Compose.
The deploy command and all 6 smoke checks passed. One optional request is declined: the default value applies.

## Result
DEPLOYED

## Environment
| Item | Value |
|---|---|
| Name | demo (rootless Podman, project `shoplite`) |
| URL | https://localhost:8443 |
| Version | bb56627115de17fcb20f0baf4158572c155d9fdd |
| Deployed at | 2026-12-27T17:04Z |

## Deployment requests
| ID | Kind | Name | Status | Evidence |
|---|---|---|---|---|
| T-01.1 | config | CLEANUP_INTERVAL_MIN | declined | Optional. `compose.yaml` does not pass this name to the app container, so I cannot set it. The default of 60 minutes applies. To change it, a person must add the name to the `app` environment in `src/deploy/compose.yaml`. |

Tasks T-02 to T-09 have no deployment request. The database tables are created by the app code (T-01). No migration step ran.

## Smoke
| Check | Result | Evidence |
|---|---|---|
| health | pass | `node src/deploy/smoke.js`: PASS health |
| products | pass | PASS products |
| cart page | pass | PASS cart page |
| checkout page | pass | PASS checkout page (read-only GET) |
| redirect | pass | PASS redirect (HTTP to HTTPS) |
| thin page | pass | PASS thin page |

## Risks
- The proxy test TC-56 did not run in the test sandbox (see quality-report.md). The rate limit on `/checkout` is checked by config review only.
- The 30-day cleanup uses the default interval of 60 minutes. A person cannot change it without a code change.
- The seed step skipped: the catalog already had data.

## Open questions
### Q1. Should CLEANUP_INTERVAL_MIN reach the app container?
Why it matters: A person cannot tune the 30-day cleanup timer on the host without it.

| Option | Result | Cost |
|---|---|---|
| A. Keep the default of 60 minutes | No code change | The interval is fixed |
| B. Add the name to `compose.yaml` in a later task | A person can set the interval | One small code change |

Default used: A
Why the default: The value is optional, and 60 minutes is enough for a demo.
Reviewer action: choose A or B
