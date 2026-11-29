---
artifact: product
pbi: 1
status: approved
harness_version: 1.3.5
template_version: 1.1.0
upstream: {}
decisions:
  Q1: A (default)
  Q3: A (default)
  Q4: A (default)
  Q2: 'B (reviewer manhnd1105, PR #8)'
template: product
section_lines:
  User stories: 30
  Definition of Ready: 12
  Open questions: 60
no_na:
- Summary
- Problem
- Scope
- User stories
---
# Product: Product catalog

## Summary
We build a simple, read-only product catalog for shoppers.
Shoppers can see the list of products, open one product, and filter the list by category.
Shoppers need to see what we sell. This is the first version.

## Problem
Shoppers cannot see what we sell. There is no list of products and no product details page.
This affects all shoppers.

## Value
- Shoppers can find what we sell without help.
- Shoppers can find a product in one category faster with the filter.
- The PBI gives no target number. The team can add a metric in a later PBI.

## Scope
- List the products.
- Show one product with its details.
- Filter the list of products by category.

## Out of scope
- Add, change or delete products (product management).
- Search by text.
- Sort the list.
- Cart, checkout and payment.
- Stock and price changes in real time.
- Login and user accounts.

## User stories
| ID | As a | I want | So that |
|---|---|---|---|
| US-01 | shopper | to see a list of the products | I know what we sell |
| US-02 | shopper | to open one product and see its details | I can decide if the product is right for me |
| US-03 | shopper | to filter the list of products by one category | I see only the products that I am interested in |

INVEST check:

| ID | I | N | V | E | S | T | Note |
|---|---|---|---|---|---|---|---|
| US-01 | Yes | Yes | Yes | Yes | Yes | Yes | Page size: see Q3 |
| US-02 | Yes | Yes | Yes | Yes | Yes | Yes | Detail fields: see Q1 |
| US-03 | Yes | Yes | Yes | Yes | Yes | Yes | Uses the list from US-01. A product can have many categories (Q2) |

User flow (US-01 to US-03):

```text
[Product list] --choose category--> [Filtered list] --clear filter--> [Product list]
      |                                   |
      +--------open product---------------+--> [Product details]
```

## Definition of Ready
- [x] Each story passes INVEST.
- [x] Scope and out of scope are clear.
- [x] Every open question has a default.
- [ ] Acceptance criteria are agreed with a human. The PBI has the label "needs-human".

## Open questions
### Q1. Which details does the product page show?
Why it matters: The PBI says "details" but does not list the fields.

| Option | Result | Cost |
|---|---|---|
| A. Name, price, description, category, one image | Simple first version | Low |
| B. Option A plus stock status and more images | Richer page | Needs stock data and an image gallery |

Default used: A
Reviewer action: choose A or B

### Q2. Can a product be in more than one category?
Why it matters: It changes the data model and the filter result.

| Option | Result | Cost |
|---|---|---|
| A. One category for each product | Simple filter and data model | Some products fit badly |
| B. Many categories for each product | More flexible | More complex data model |

Default used: B (reviewer choice in PR #8)
Reviewer action: none. The reviewer chose B in PR #8.

### Q3. Does the product list show all products on one page?
Why it matters: A long list can be slow to load and hard to read.

| Option | Result | Cost |
|---|---|---|
| A. Pages of 20 products | Fast load for a large catalog | Page controls are necessary |
| B. All products on one page | Simplest | Slow when the catalog is large |

Default used: A
Reviewer action: choose A or B

### Q4. What does the shopper see when a product or a category does not exist?
Why it matters: The shopper needs a clear result, not an error.

| Option | Result | Cost |
|---|---|---|
| A. "Not found" message for a product. Empty list with a message for a category | Clear for the shopper | Low |
| B. Go back to the full list | No dead end | The shopper does not know what went wrong |

Default used: A
Reviewer action: choose A or B
