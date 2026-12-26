---
artifact: adr-madr
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  plan.md: 5c951388954f8dc425638636de9dd1e66b6c0bb5
decisions: {}
template: adr-madr
---

# ADR-06: Store orders in the tables orders and order_lines, with integer money and epoch time

## Context and problem statement
Checkout (P-01) creates orders. Payment (P-02, PBI 56) and order view (P-03, PBI 57) read and change them.
An order keeps the delivery details, the lines as at placement, the total and the payment state "unpaid" (REQ-06, BR-01, BR-02).
The cleanup deletes orders 30 days after creation (REQ-16). All data stays in the one SQLite file (ADR-02).

## Decision drivers
- One shape for P-01, P-02 and P-03, so later PBIs add no migration of existing rows.
- Exact money values. No rounding errors in a total.
- A simple and indexed age check for the cleanup (REQ-16).
- An order keeps its lines after a product changes or goes away (BR-01, REQ-11).
- Only the server sets the payment state (architecture TH-03, SC-03).

## Considered options
- A. Two tables. `orders` has `reference`, `checkout_token`, `created_at` (INTEGER, epoch seconds), `total_minor` (INTEGER), `currency`, `payment_state` (TEXT with CHECK) and 5 delivery fields. `order_lines` has `order_id` (FK, `ON DELETE CASCADE`), `product_id` (no FK), `name`, `unit_minor` and `quantity`.
- B. One table `orders` with the lines as one JSON text column.
- C. As A, but money as REAL and time as ISO 8601 text.
- D. As A, with a separate table `order_payments` for the payment state.

## Decision outcome
Chosen option: "A", because it matches `price_minor` in the catalog, gives exact sums, and makes the cleanup one indexed `DELETE`.
`ON DELETE CASCADE` removes the lines with their order. SQLite enforces it only with `PRAGMA foreign_keys = ON`, so the app sets it on each connection.
`product_id` has no foreign key, so a product delete never blocks an order or the cleanup.
The `payment_state` CHECK lists the permitted values. P-01 uses only `unpaid`. P-02 adds its values to the CHECK in its own schema change.
The `reference` (128 random bits, REQ-07) is the only public ID. The `id` row number never leaves the server (architecture TH-05).

## Consequences
- Good: P-02 and P-03 read one known shape. P-03 reads an order by the UNIQUE `reference`.
- Good: the index `orders_created_at` keeps the cleanup fast at any order count.
- Good: the backup job removes `orders` rows, and the cascade removes `order_lines` from the copy too (D-05, BR-05).
- Bad: a change of the CHECK in SQLite needs a table rebuild. P-02 must do it in one migration, or set all its states in T-01 of PBI 55. See the note below.
- Bad: epoch seconds are not easy to read in a database tool. Use `datetime(created_at, 'unixepoch')`.
- Bad: option B cannot index or check a line, and P-03 must parse JSON. Option C gives rounding errors and slower age compares. Option D adds a join for one value with one owner.
- Note for T-01: put the P-02 states in the CHECK now if the PBI 56 plan names them. If not, P-02 rebuilds the table.
- Architecture change: none. The Logical view already puts orders in the SQLite file (ADR-02).
