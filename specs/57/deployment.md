---
artifact: deployment
pbi: 57
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  quality-report.md: fcb8f801ca76b7f6e94393e16f717978f380f25d
  project:architecture.md: d1141a6e9d1e9f026c2a8f4839b789c7378dbcbc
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

# Deployment: View an order

## Summary
Deployed the merged code of PBI #57 to the demo host on rootless Podman.
The deploy command and all 7 smoke checks passed. No task asked for a configuration, secret, resource or migration.

## Result
DEPLOYED

## Environment
| Item | Value |
|---|---|
| Name | demo host (rootless Podman, project `shoplite`) |
| URL | https://localhost:8443 (smoke default HTTPS port) |
| Version | 11f35577df36f7e0e082432f8db1a78afbd9e9e5 |
| Deployed at | 2026-12-28T09:54Z |

## Deployment requests
| ID | Kind | Name | Status | Evidence |
|---|---|---|---|---|
| T-01.1 | none | N/A | declined | Dev note 57-T-01 lists no request: pure helper functions. |
| T-02.1 | none | N/A | declined | Dev note 57-T-02 lists no request: one read function. |
| T-03.1 | none | N/A | declined | Dev note 57-T-03 lists no request: one service function. |
| T-04.1 | none | N/A | declined | Dev note 57-T-04 lists no request: views and CSS only. |
| T-05.1 | none | N/A | declined | Dev note 57-T-05 lists no request: one read route. |
| T-06.1 | none | N/A | declined | Dev note 57-T-06 lists no request: one link and one read-only check. |
| T-07.1 | none | N/A | declined | Dev note 57-T-07 lists no request: tests only. |

## Smoke
| Check | Result | Evidence |
|---|---|---|
| health | pass | `node src/deploy/smoke.js`: PASS health |
| products | pass | PASS products |
| cart page | pass | PASS cart page |
| checkout page | pass | PASS checkout page |
| redirect | pass | PASS redirect |
| thin page | pass | PASS thin page |
| order page | pass | PASS order page (new check for PBI #57) |

## Risks
- The quality report notes the live proxy test (`npm run test:proxy`) did not run. CI must run it (defect D-01).
- The proxy writes no access log. A person must set a host log format if one is added later.
- The seed step skipped because the catalog already had data. This is expected.
