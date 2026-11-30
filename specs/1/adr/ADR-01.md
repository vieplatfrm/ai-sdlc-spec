---
artifact: adr-madr
pbi: 1
status: approved
harness_version: 1.4.2
template_version: 1.1.0
upstream:
  requirements.md: b6cc9e19a2971175a297d6b0be9153665c357561
decisions: {}
template: adr-madr
---
# ADR-01: Store the catalog in one SQLite file with better-sqlite3

## Context and problem statement
The code repo has no data store. The catalog needs products, categories and a many-to-many link (BR-01, REQ-12).
Pages must sort by name and count the total pages (REQ-01, REQ-03, REQ-04) with p95 500 ms or less at 10,000 products.
An operator changes product data outside the app, because product management is out of scope (REQ-17).

## Decision drivers
- p95 500 ms or less at 50 requests/s with 10,000 products.
- No new server to run for version 1 ("Keep it simple" in PBI #1).
- Tests must run in CI with no external service (Maintainability: 80% line coverage).
- A writer (the seed job) and the app must use the same data at the same time.

## Considered options
- A. SQLite file, `better-sqlite3` driver, WAL mode, behind a repository module.
- B. PostgreSQL server, `pg` driver, behind a repository module.
- C. JSON file that the app loads into memory at start.

## Decision outcome
Chosen option: "A", because it needs no database server and an indexed query on 10,000 rows takes a few milliseconds.
Tests use the same SQL with an in-memory database (`:memory:`).
WAL mode lets the seed job write while the app reads.
The repository module hides SQLite, so a change to option B touches one module only.

Schema (summary): `products(id, name, description, price_minor, currency, image_path)`,
`categories(id, slug, name)`, `product_categories(product_id, category_id)`.
Indexes: `products(name COLLATE NOCASE, id)` and `product_categories(category_id, product_id)`.
All queries use bound parameters (TH-01).

## Consequences
- Good: no new server. One file to back up. CI needs no database service.
- Good: the sort `ORDER BY name COLLATE NOCASE, id` puts each product on exactly one page (REQ-03).
- Bad: one app instance only. Many instances on many hosts need option B (see Q2 in solution.md).
- Bad: `better-sqlite3` is a native module. The build host needs a prebuilt binary for its platform or a C++ toolchain.
- Bad: option C was rejected because a data change needs an app restart, and the app must then do the paging and the filter in code.
