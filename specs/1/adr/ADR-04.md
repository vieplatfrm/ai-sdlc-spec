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
# ADR-04: Page with LIMIT and OFFSET, page size from configuration, 404 for a page out of range

## Context and problem statement
The list and the filtered list show pages of 20 products or fewer (REQ-01, REQ-13) in name order (REQ-03).
The shopper sees "Page n of m" (REQ-04) and "Page not found" for a page larger than the total (REQ-05).
The page size must change with 0 code changes (Flexibility target).

## Decision drivers
- Each product must be on exactly one page (REQ-03).
- Page numbers in links and bookmarks (REQ-04, REQ-05).
- 10,000 products or fewer (Performance target).

## Considered options
- A. Page number in the URL (`?page=n`), SQL `LIMIT size OFFSET (n-1)*size`, a `COUNT(*)` for the total.
- B. Cursor (keyset) paging with `?after=<name,id>`.

## Decision outcome
Chosen option: "A", because REQ-04 and REQ-05 need page numbers and a total. A cursor gives neither.
At 10,000 rows the largest offset costs a few milliseconds with the name index.
Rules:
- `PAGE_SIZE` comes from configuration, default 20, allowed 1 to 20 (REQ-01). The app does not start with another value.
- Sort: `name COLLATE NOCASE, id`. The `id` breaks ties, so each product is on exactly one page (REQ-03).
- `page` must be a whole number from 1 to 10,000. Another value gives 404 "Page not found".
- Page 1 is always valid. 0 products give page 1 with "No products yet" (REQ-06), or "No products in this category" (REQ-15).
- A page larger than the total pages gives 404 "Page not found" (REQ-05).

## Consequences
- Good: page links are stable and can be bookmarked.
- Good: one code path for the full list and the filtered list (REQ-13).
- Bad: if data changes between two page views, a product can move to the next page. BR-06 accepts data up to 5 minutes old.
