---
artifact: adr-madr
pbi: 57
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  plan.md: 975bbada11c5088eb24ddbfbbc811a4e4124446e
decisions: {}
template: adr-madr
---

# ADR-10: Use one order read in src/orders and fail closed on an unknown payment state

## Context and problem statement
The order page (P-03, PBI 57) reads an order and its lines by reference (REQ-02 to REQ-05, REQ-09).
Payment (P-02, PBI 56) reads the same order to show it and to set the payment state (BR-04, SC-03). Two read paths can drift: one can show delivery columns (REQ-08) or a different total.
The page shows only "unpaid", "paid" or "failed" (REQ-04, requirements Q1: A). The `payment_state` CHECK of ADR-06 can permit more values later.

## Decision drivers
- One query for the order shape, so P-02 and P-03 show the same order.
- The delivery columns never reach a page (REQ-08, plan TH-05).
- A whole order or nothing (REQ-09, architecture Reliability).
- A shopper never sees an unknown or wrong state.
- A new state is a visible, reviewed change, not a silent one.

## Considered options
- A. One module `src/orders/repository.js` with `readOrderByReference(db, reference)`. It selects named columns in one read transaction and returns the order with its lines, or `null`. P-02 imports it. One constant `PAYMENT_STATES = ["unpaid", "paid", "failed"]` in `src/orders/` lists the states. A stored value not in the list gives the 503 page and a log line with no reference.
- B. As A, but an unknown state shows as "unknown" on a 200 page.
- C. Each module (checkout, payment, orders) has its own SQL query for the order.
- D. A SQLite view `order_public` with the public columns. Each module queries the view.

## Decision outcome
Chosen option: "A", because one function holds the column list, the transaction and the state check, and it fails closed.
Rules for all PBIs:
- Only `src/orders/repository.js` reads an order for display. Other modules call it. They do not write their own `SELECT` on `orders` for display.
- The function never selects `full_name`, `street`, `city`, `postal_code` or `country`. A write module (P-01 placement, P-02 payment) keeps its own write SQL.
- `PAYMENT_STATES` and the `payment_state` CHECK of ADR-06 list the same values. A test compares them.
- P-02 uses the names "unpaid", "paid" and "failed". A new state needs an update of this ADR, the constant, the CHECK and the page text in one PBI.
- The service, not the repository, checks the state. An unknown state gives `{status: 503}` (plan Behaviour step 5).

## Consequences
- Good: P-02 and P-03 show the same order with the same columns. A change of the shape is in one file.
- Good: an unknown state never reaches a shopper, and the log shows the problem at once.
- Bad: a P-02 bug that writes an unknown state makes the order page give 503 for that order. The P-02 plan must test each state with the order page.
- Bad: P-02 depends on a module of P-03. If PBI 56 starts first, it creates `src/orders/repository.js` with this contract.
- Bad: option B shows a state that the requirements do not permit (REQ-04). Option C lets the column lists drift (REQ-08). Option D adds a schema object that a CHECK change of ADR-06 must also rebuild.
- Architecture change: none. The Development view already puts `orders` in its own folder in `src/`.
