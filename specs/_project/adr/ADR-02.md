---
artifact: adr-madr
pbi: _project
status: approved
harness_version: 1.16.2
template_version: 1.1.0
upstream:
  brief.md: 87582c04d29528ec80f7a7cae7032600be699df7
decisions: {}
template: adr-madr
---

# ADR-02: Keep one application and one SQLite file for the full purchase journey

## Context and problem statement
Checkout (P-01), payment (P-02) and order view (P-03) add data that changes, and checkout changes stock.
The catalog and the cart already use one Express app and one SQLite file, and the brief keeps them.

## Decision drivers
- Stock and order must change together or not at all.
- p95 500 ms or less at 50 requests/s.
- Keep the existing work, with no new server.
- Orders must go away after 30 days.

## Considered options
- A. One Express app with one module for each area, and orders in the existing SQLite file.
- B. The same app with a PostgreSQL container for all data.
- C. Separate order and payment services with their own data stores.

## Decision outcome
Chosen option: "A", because one local transaction covers stock and order, and no new server is necessary.
Writes are short, so the single SQLite writer is enough for the target load. A load test must confirm this.
The `backup` container uses the SQLite backup function. It then removes all order rows from the copy.

## Consequences
- Good: no change to the existing catalog and cart data.
- Good: tests need no external service.
- Bad: one app instance only. A second host needs option B and a data migration.
- Bad: `better-sqlite3` is synchronous, so a long write blocks all requests.
- Bad: a restore from a backup has no orders.
