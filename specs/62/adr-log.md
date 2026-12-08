---
artifact: adr-log
pbi: 62
status: approved
harness_version: 1.19.1
template_version: 1.1.0
upstream:
  plan.md: f883c4b2838ee32ae07e5f65e5792fee7333d869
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
This PBI created 2 ADRs: ADR-03 (internal network) and ADR-04 (app base image).
Both answer TL requests H-01 and H-02. Both agree with the plan. No existing ADR is superseded.

## ADRs
One row for each request of the TL (`handoffs.md`) and each decision you made on your own. The ADR files are in `specs/_project/adr/`. If no ADR is needed, write `N/A: no ADR is needed, because <reason>.`

| Handoff | ADR | Action | Note |
|---|---|---|---|
| H-01 | ADR-03 | created | `app` and `backup` only on the internal network `backend`. `proxy` on `edge` and `backend` (REQ-08, REQ-21) |
| H-02 | ADR-04 | created | `node:22-bookworm-slim`, pinned patch version, build stage and run stage, `USER node` (REQ-20) |

## Risks
- ADR-03 does not block `proxy`. With a public DNS name, Caddy calls the ACME server. A later PBI with a real domain must check REQ-21 again.
- ADR-03 changes the Physical view. `project:architecture.md` must add the networks `edge` and `backend`.
- ADR-04 pins a patch tag, not a digest. A rebuilt tag can change the image.
