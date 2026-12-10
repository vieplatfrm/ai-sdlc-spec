---
artifact: adr-log
pbi: 62
status: approved
harness_version: 1.20.0
template_version: 1.1.0
upstream:
  plan.md: 2e4b64b3e9f434b04d44802d5b30f0daa1c4fb33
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
This PBI created 2 ADRs (ADR-03 internal network, ADR-04 app base image) for TL requests H-01 and H-02.
Rework round 1 of the plan (F-01, T-09 to T-11) updated ADR-03: the 2 proxy host ports can move. No new ADR is necessary.
No existing ADR is superseded. ADR-01, ADR-02 and ADR-04 need no change.

## ADRs
One row for each request of the TL (`handoffs.md`) and each decision you made on your own. The ADR files are in `specs/_project/adr/`. If no ADR is needed, write `N/A: no ADR is needed, because <reason>.`

| Handoff | ADR | Action | Note |
|---|---|---|---|
| H-01 | ADR-03 | created | `app` and `backup` only on the internal network `backend`. `proxy` on `edge` and `backend` (REQ-08, REQ-21) |
| H-02 | ADR-04 | created | `node:22-bookworm-slim`, pinned patch version, build stage and run stage, `USER node` (REQ-20) |
| SA (plan Rework round 1) | ADR-03 | updated | Proxy host ports from `HTTP_PORT` and `HTTPS_PORT`, defaults 80 and 443. Only `proxy` publishes ports (REQ-08, F-01, Q3) |

## Risks
- ADR-03 does not block `proxy`. With a public DNS name, Caddy calls the ACME server. A later PBI with a real domain must check REQ-21 again.
- ADR-03 changes the Physical view. `project:architecture.md` must add the networks `edge` and `backend`.
- With moved ports, REQ-08 does not pass word for word until a person decides plan Q3. A public name with moved ports gets no trusted certificate.
- ADR-04 pins a patch tag, not a digest. A rebuilt tag can change the image.
