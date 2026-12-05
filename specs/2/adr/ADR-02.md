---
artifact: adr-madr
pbi: 2
status: approved
harness_version: 1.10.1
template_version: 1.1.0
upstream:
  requirements.md: 13961b002b09084c6e454b9a159accf07d044786
decisions: {}
template: adr-madr
---

# ADR-02: Add a stock column to the catalog products table and read it with no cache

## Context and problem statement
The cart needs a source of price and stock data (product Q6: A, BR-05). The code has prices in the SQLite `products` table, but no stock data.
The cart must use the values that the data source holds at each cart open or change (REQ-13). The 60 s catalog cache does not apply (BR-06).

## Decision drivers
- Reuse the PBI #1 data store and repository (PBI #1 ADR-01).
- Current price and stock on each cart open and change (REQ-13, REQ-14, REQ-16).
- p95 1 s or less with 50 cart lines at 50 requests/s.
- Product management is out of scope. An operator or the seed job writes stock.

## Considered options
- A. Add `stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0)` to `products`. Add one repository query `findStock(ids)` that reads id, name, price, currency and stock for up to 50 IDs. No cache.
- B. A separate `stock` table (`product_id`, `available`) in the same SQLite file, joined in the query.
- C. A separate inventory service that the app calls over HTTP.

## Decision outcome
Chosen option: "A", because it is one column and one indexed query in the store that already exists.
- The query uses one bound parameter with a JSON list of IDs and `json_each`, so it stays one statement for 1 to 50 IDs (TH-01 of PBI #1).
- `open.js` adds the column with `ALTER TABLE` when an existing file does not have it. The seed job writes a stock value.
- The cart code calls the repository directly, not the cached repository (BR-06).
- A product that the query does not return is "Product not available" (REQ-18).

## Consequences
- Good: No new process or network call. One primary key lookup for 50 IDs takes a few milliseconds.
- Good: The catalog pages do not change, because they do not show stock.
- Bad: Existing products have stock 0 until an operator or the seed job sets a value.
- Bad: Stock and catalog share one file. A later inventory system needs a new source module (option C).
