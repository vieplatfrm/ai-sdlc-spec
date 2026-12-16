---
artifact: adr-log
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  plan.md: c47ec8cd2147a35384afd189cbcb8d7e87da0980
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
This PBI created 2 ADRs: ADR-03 (internal network, H-01) and ADR-04 (app base image, H-02). Later plan rounds updated only ADR-03.
This run: REQ-08 now names the 2 proxy ports (PR #104), and the plan adds T-15. ADR-03 gets 2 updated consequences. The decision stays the same.
No ADR is superseded. ADR-01, ADR-02 and ADR-04 need no change.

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
| SA (plan REQ-08 change, T-15) | ADR-03 | updated | REQ-08 permits the 2 proxy ports (Q3: B). Moved ports now meet REQ-08. The hosting line is already changed. T-15 adds a check from another host. The decision stays the same (REQ-08, F-01) |

## Risks
- ADR-03 does not block `proxy`. With a public DNS name, Caddy calls the ACME server. A later PBI with a real domain must check REQ-21 again.
- ADR-03 changes the Physical view. `project:architecture.md` must add the networks `edge` and `backend`.
- T-15 needs a second host. If the host firewall drops port 3000 with no answer, the check fails with a timeout. A person must open the 2 proxy ports, or let port 3000 refuse.
- TC-66 samples TCP sockets about each 0.5 s. It can miss a very short connection or UDP traffic, so it is evidence, not the block.
- ADR-04 pins a patch tag, not a digest. A rebuilt tag can change the image.
