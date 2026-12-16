---
artifact: adr-log
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  plan.md: ca191154b3b26270784170308f59804807f4ee69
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
This run created ADR-05 for H-03 and updated ADR-03. `proxy` keeps the real client address with the slirp4netns port handler and reaches `app` on a Unix socket (D-14).
Earlier runs created ADR-03 (H-01) and ADR-04 (H-02). Plan Rework round 5 adds no request, so this run adds no ADR. No ADR is superseded.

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
| SA (plan Podman move, T-16 to T-21) | ADR-03 | updated | Defaults 8080 and 8443. Rule tested on rootless Podman. Option B needs root. A public name needs a root forward from 80 and 443 (REQ-08, REQ-21) |
| SA (plan Podman move, T-16 to T-21) | ADR-04 | updated | Same base image on Podman. Use the full image name, so a short-name prompt cannot stop the build (REQ-20) |
| SA (plan Podman move, Q5) | N/A | none | N/A: no ADR is needed, because the Q5 cutover is a one-time host step, not a lasting design decision (REQ-06) |
| H-03 | ADR-05 | created | `proxy` uses `slirp4netns:port_handler=slirp4netns`, so the rate limit sees each client. `app` listens on a Unix socket in volume `run` (D-14, REQ-08, REQ-21) |
| H-03 | ADR-03 | updated | `proxy` leaves `edge` and `backend`. `edge` is removed. The rule for `app` and `backup` stays (REQ-21) |
| SA (plan Rework round 5, F-06) | N/A | none | N/A: no ADR is needed, because round 5 has only person steps for demo proof and no design change (REQ-01 to REQ-21) |

## Risks
- ADR-05: the Compose provider sends `network_mode` through the Podman socket. If Podman 4.9 rejects the slirp4netns option there, T-22 fails. The fallback is pasta (option B), which needs the `passt` package.
- ADR-05: T-22 must also change the start file of `app` and `config.js` for `APP_SOCKET`. The plan file list of T-22 permits files that the ADR names.
- ADR-05: the slirp4netns port handler is slower. The p95 load test of P-01 must go through `proxy`.
- The architecture Physical view and `sa-physical` still show `edge`. A person or the next architecture update must change them.
- ADR-03 does not block `proxy`. With a public DNS name, Caddy calls the ACME server. A later PBI with a real domain must check REQ-21 again.
- A public name needs 80 and 443. Rootless Podman cannot publish them, so a person must add a root port forward. That forward must reach only `proxy`.
- ADR-04 asks for the full image name. No task in the plan names it. The Developer can add it in T-18, or the TL can add a task.
- T-15 needs a second host. If the host firewall drops port 3000 with no answer, the check fails with a timeout.
- TC-66 samples TCP sockets about each 0.5 s. It can miss a very short connection or UDP traffic, so it is evidence, not the block.
- ADR-04 pins a patch tag, not a digest. A rebuilt tag can change the image.
