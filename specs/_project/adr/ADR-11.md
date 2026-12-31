---
artifact: adr-madr
pbi: 56
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  plan.md: 1d38bf958d889392d0ac5a3d730b89d41697e1ad
decisions: {}
template: adr-madr
---

# ADR-11: Record each successful payment in the table payments, and keep the payment state in orders

## Context and problem statement
The simulated payment (P-02, PBI 56) must keep the paid amount and give at most 1 successful payment for an order (REQ-05, REQ-11, REQ-12).
The order state must change in 1 atomic operation and be only "unpaid" or "paid" (REQ-14). A failure changes nothing (REQ-07, REQ-13).
The order page (PBI 57) and later refund PBIs read the payment. So the shape of the payment record must be stable.

## Decision drivers
- At most 1 successful payment for each order, also for parallel submits (REQ-11, plan TH-04).
- The amount comes from `orders.total_minor` on the server (REQ-12, architecture TH-03).
- No table rebuild of `orders` and no new payment state (ADR-06, ADR-10).
- Readers use one known state field, `orders.payment_state` (ADR-10).
- The cleanup and the backup remove payments with their orders (ADR-08, D-05).

## Considered options
- A. A new table `payments` with `order_id` (UNIQUE, FK to `orders(id)`, `ON DELETE CASCADE`), `payment_token` (UNIQUE), `amount_minor` (INTEGER, CHECK >= 0) and `created_at` (epoch seconds). Only successful payments get a row. `orders.payment_state` stays the state field.
- B. Add `payment_token`, `paid_amount_minor` and `paid_at` columns to `orders`.
- C. A table `payment_attempts` with one row for each try (success and failure) and a result column. The state comes from the rows.

## Decision outcome
Chosen option: "A", because the UNIQUE `order_id` gives at most 1 success in the schema, and `orders` needs no rebuild.
Rules for all PBIs:
- The pay write runs in one `immediate` transaction: insert the `payments` row, then `UPDATE orders ... WHERE id = ? AND payment_state = 'unpaid'`. If 0 rows change, roll back.
- `amount_minor` is a copy of `orders.total_minor`. A value from the client is never stored.
- A failed result writes no row. The order stays "unpaid". PBI 56 does not write "failed".
- `orders.payment_state` is the only state that a page shows (ADR-10). A reader that needs the amount or the time joins `payments` on `order_id`.
- A refund PBI changes this model in a new ADR that updates or supersedes this ADR. It adds its own table or state, and it updates ADR-10 for any new state.
- The table is created with `IF NOT EXISTS`, so a deploy keeps old data.

## Consequences
- Good: the database itself refuses a second success for an order and a reused payment token.
- Good: `orders` and its CHECK stay as they are. The cleanup cascade removes the payment, and the backup copy has no payment rows.
- Good: the paid amount and the time are kept for PBI 57 and for later refunds.
- Bad: the state is in `orders` and the record is in `payments`. The one transaction keeps them the same. A test must check that each "paid" order has exactly 1 row.
- Bad: failed tries leave no record. Only the log line shows them (architecture TH-12). A later need for a try history needs a new table.
- Bad: the CHECK of ADR-06 still allows "failed". ADR-10 lists it, but this PBI never writes it.
- Bad: option B puts payment fields with no rows on each unpaid order, and a second payment needs a rebuild. Option C needs a query to find the state, and it cannot use a UNIQUE index for "1 success".
- Architecture change: none. The data stays in the one SQLite file (ADR-02). ADR-06 option D was about the state only, and the state stays in `orders`.
