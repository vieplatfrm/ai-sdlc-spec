---
artifact: adr-log
pbi: 57
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  plan.md: 975bbada11c5088eb24ddbfbbc811a4e4124446e
decisions: {}
template: adr-log
section_lines:
  ADRs: 30
no_na:
  - Summary
  - ADRs
---

# ADR log: View an order

## Summary
This PBI created 2 ADRs (ADR-09, ADR-10), one for each request of the TL. No existing ADR is updated or superseded.
Neither ADR changes the architecture. ADR-09 adds `X-Robots-Tag: noindex` to the architecture control TH-06.

## ADRs
One row for each request of the TL (`handoffs.md`) and each decision you made on your own. The ADR files are in `specs/_project/adr/`. If no ADR is needed, write `N/A: no ADR is needed, because <reason>.`

| Handoff | ADR | Action | Note |
|---|---|---|---|
| H-01 | ADR-09 | created | `GET /orders/<reference>`, no-store, noindex and no-referrer on every status, one fixed 404 body, no reference in logs |
| H-02 | ADR-10 | created | One `readOrderByReference` in `src/orders/` for P-02 and P-03. `PAYMENT_STATES` matches the CHECK. An unknown state gives 503 |

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| The proxy access log keeps the order path | A person with host access can read references | Leave the path out of the Caddy log format, or a person accepts it on the demo host (ADR-09) |
| P-02 writes a state outside `PAYMENT_STATES` | The order page gives 503 for that order | The CHECK of ADR-06 blocks it. A test compares the CHECK and the constant (ADR-10) |
| PBI 56 starts before PBI 57 | Two PBIs create `src/orders/repository.js` | The first PBI creates it with the ADR-10 contract. The second reuses it |
