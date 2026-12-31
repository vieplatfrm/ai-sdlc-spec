---
artifact: adr-log
pbi: 56
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  plan.md: 1d38bf958d889392d0ac5a3d730b89d41697e1ad
decisions: {}
template: adr-log
---

# ADR log: Pay with test payment

## Summary
This PBI created 1 ADR (ADR-11) and updated 1 ADR (ADR-07).
ADR-11 sets the payment record. ADR-07 now holds the repeat rule for all write routes.

## ADRs
One row for each request of the TL (`handoffs.md`) and each decision you made on your own. The ADR files are in `specs/_project/adr/`.

| Handoff | ADR | Action | Note |
|---|---|---|---|
| H-01 | ADR-11 | created | Table `payments`, UNIQUE token and order, success rows only, state stays in `orders.payment_state` |
| H-02 | ADR-07 | updated | Repeat rule table: replay 200, other token 409, token of another target 400, guard 0 rows 409 |

## Risks
| Risk | Mitigation |
|---|---|
| The state in `orders` and the row in `payments` drift | One immediate transaction. A test checks 1 row for each "paid" order (ADR-11) |
| A later PBI writes "failed", which the CHECK still allows | ADR-10 fails closed. A new state needs an ADR-10 update |
| A refund PBI needs a different model | It writes a new ADR that updates or supersedes ADR-11 |
