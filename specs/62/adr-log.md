---
artifact: adr-log
pbi: 62
status: approved
harness_version: 1.22.1
template_version: 1.1.0
upstream:
  plan.md: dc612f17f26e5a78e69989d63ff8ef5a8da87e64
decisions: {}
template: adr-log
section_lines:
  ADRs: 30
no_na:
  - Summary
  - ADRs
---

# ADR log: Foundation: deployment base

## Summary
This PBI created 2 ADRs: ADR-03 (internal network, H-01) and ADR-04 (app base image, H-02).
Rework round 2 of the plan (F-01, T-12) needs no new ADR. It corrects 1 consequence of ADR-03: the proof of REQ-21.
No decision changes and no ADR is superseded. ADR-01, ADR-02 and ADR-04 need no change.

## ADRs
One row for each request of the TL (`handoffs.md`) and each decision you made on your own. The ADR files are in `specs/_project/adr/`. If no ADR is needed, write `N/A: no ADR is needed, because <reason>.`

| Handoff | ADR | Action | Note |
|---|---|---|---|
| H-01 | ADR-03 | created | `app` and `backup` only on the internal network `backend`. `proxy` on `edge` and `backend` (REQ-08, REQ-21) |
| H-02 | ADR-04 | created | `node:22-bookworm-slim`, pinned patch version, build stage and run stage, `USER node` (REQ-20) |
| SA (plan Rework round 1) | ADR-03 | updated | Proxy host ports from `HTTP_PORT` and `HTTPS_PORT`, defaults 80 and 443. Only `proxy` publishes ports (REQ-08, F-01, Q3) |
| SA (plan Rework round 2) | ADR-03 | updated | The run-time test TC-66 cannot prove REQ-21 yet (plan Q4). The decision stays the same |
| SA (plan Rework round 2) | N/A | none | T-12 corrects a field name in `smoke.js`. This is a code bug, not a design decision (REQ-11) |

## Risks
- ADR-03 does not block `proxy`. With a public DNS name, Caddy calls the ACME server. A later PBI with a real domain must check REQ-21 again.
- ADR-03 changes the Physical view. `project:architecture.md` must add the networks `edge` and `backend`.
- With moved ports, REQ-08 does not pass word for word until a person decides plan Q3. A public name with moved ports gets no trusted certificate.
- ADR-04 pins a patch tag, not a digest. A rebuilt tag can change the image.
- No test proves the rule of ADR-03 at run time. With plan Q4 option A, the next demo can fail REQ-21.
