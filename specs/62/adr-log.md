---
artifact: adr-log
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  plan.md: 5e5881a4856b4dbf500e01e6d0c3d4db5ec10bcc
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
Rework round 3 of the plan (T-13, T-14) needs no new ADR. It updates 1 consequence of ADR-03: TC-66 can now prove REQ-21 at run time.
No decision changes and no ADR is superseded. ADR-01, ADR-02 and ADR-04 need no change.

## ADRs
One row for each request of the TL (`handoffs.md`) and each decision you made on your own. The ADR files are in `specs/_project/adr/`. If no ADR is needed, write `N/A: no ADR is needed, because <reason>.`

| Handoff | ADR | Action | Note |
|---|---|---|---|
| H-01 | ADR-03 | created | `app` and `backup` only on the internal network `backend`. `proxy` on `edge` and `backend` (REQ-08, REQ-21) |
| H-02 | ADR-04 | created | `node:22-bookworm-slim`, pinned patch version, build stage and run stage, `USER node` (REQ-20) |
| SA (plan Rework round 1) | ADR-03 | updated | Proxy host ports from `HTTP_PORT` and `HTTPS_PORT`, defaults 80 and 443. Only `proxy` publishes ports (REQ-08, F-01, Q3) |
| SA (plan Rework round 2) | N/A | none | N/A: no ADR is needed, because T-12 corrects a field name in `smoke.js`. This is a code bug, not a design decision (REQ-11) |
| SA (plan Rework round 3) | ADR-03 | updated | T-14 makes TC-66 sample `app`, `backup` and `proxy` during smoke. The consequence "no run-time proof" is replaced. The decision stays the same (REQ-21, F-03) |
| SA (plan Rework round 3) | N/A | none | N/A: no ADR is needed, because T-13 makes the secret scan TC-64 strict. This is a test defect, not a design decision (REQ-20, F-02) |

## Risks
- ADR-03 does not block `proxy`. With a public DNS name, Caddy calls the ACME server. A later PBI with a real domain must check REQ-21 again.
- ADR-03 changes the Physical view. `project:architecture.md` must add the networks `edge` and `backend`.
- REQ-08 does not pass word for word with moved ports until a person chooses an F-01 option in plan Rework round 3. If the person chooses (b), the architecture hosting line must change too.
- TC-66 samples TCP sockets about each 0.5 s. It can miss a very short connection or UDP traffic, so it is evidence, not the block.
- ADR-04 pins a patch tag, not a digest. A rebuilt tag can change the image.
