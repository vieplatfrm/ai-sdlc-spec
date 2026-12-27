---
artifact: adr-log
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  plan.md: 9477bb6fa15cca8f5efabc9d0eeece9323071bfb
decisions: {}
template: adr-log
section_lines:
  ADRs: 30
no_na:
  - Summary
  - ADRs
---

# ADR log: Checkout and place order

## Summary
This PBI created 3 ADRs (ADR-06, ADR-07, ADR-08), one for each request of the TL. No existing ADR is updated or superseded.
Rework round 1 (T-10, fix F-01) needs no ADR. ADR-08 changes one line of the architecture Process view: the cleanup runs each hour.

## ADRs
One row for each request of the TL (`handoffs.md`) and each decision you made on your own. The ADR files are in `specs/_project/adr/`. If no ADR is needed, write `N/A: no ADR is needed, because <reason>.`

| Handoff | ADR | Action | Note |
|---|---|---|---|
| H-01 | ADR-06 | created | Tables `orders` and `order_lines`, integer minor units, epoch seconds, `payment_state` TEXT with CHECK |
| H-02 | ADR-07 | created | Client-made 128-bit token, UNIQUE index, lookup in one immediate transaction. P-02 uses the same pattern |
| H-03 | ADR-08 | created | Cleanup in `app` at start and each `CLEANUP_INTERVAL_MIN` minutes (default 60) |
| T-10 (rework, no handoff) | N/A | none | N/A: no ADR is needed, because T-10 only makes the page script send `seenTotal`, as the merged plan already specifies (REQ-12, TH-03) |

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| P-02 needs more `payment_state` values than the CHECK permits | P-02 must rebuild the `orders` table in SQLite | T-01 adds the P-02 states now if the PBI 56 plan names them (ADR-06) |
| `PRAGMA foreign_keys` is off on a connection | `order_lines` rows stay after the cleanup | The app sets it on each connection. T-01 tests the cascade (ADR-06) |
| A second `app` instance or host | Each instance runs the cleanup | Safe, because the `DELETE` is idempotent. Review ADR-08 with ADR-02 |
| The architecture Process view still says "each day" | Readers see two rules | The SA updates `project:architecture.md` in the next architecture run (ADR-08) |
