---
artifact: project-brief
pbi: _project
status: approved
harness_version: 1.15.0
template_version: 1.1.0
upstream: {}
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: A (default)
  Q4: A (default)
  Q5: A (default)
  Q6: A (default)
  Q7: A (default)
template: project-brief
section_lines:
  PBIs: 40
  Quality targets: 15
no_na:
  - Summary
  - Mission
  - Goals
  - Scope
  - Quality targets
  - PBIs
---

# Project brief: ShopLite

## Summary
ShopLite is a sample web shop for guest shoppers and for people who view the demo.
The catalog (issue #1) and the cart (issue #2) have specs already. This brief adds checkout, test payment and order view.

## Mission
> create a ShopLite sample ecommerce application

## Goals
- G-01: A viewer goes from the product list to a paid order in 3 minutes or less (Q1).
- G-02: All acceptance scenarios of the purchase journey pass before the release (Q1).
- G-03: The release is complete by 2027-03-31 with no paid services (Q5).

## Scope
In scope:
- The existing product catalog and cart, which this project keeps (Q5).
- Checkout, simulated payment and order view (Q3, Q4).
- Guest shoppers on a web application, on screens 360 px wide or more (Q2).

Out of scope:
- Text search, sort, accounts and product admin screens (Q2, Q3).
- Real money, payment providers and native mobile apps (Q2, Q4).
- Delivery, email, refunds and tax calculation (Q3).

## Quality targets
| Quality | Target |
|---|---|
| Availability | 99.0% each month on one host (Q6) |
| Performance | p95 500 ms or less at 50 requests/s with 10,000 products (Q6) |
| Security | OWASP ASVS 5.0 level 1 (Q6) |
| Data protection | Made-up data only, with a notice at checkout; delete orders after 30 days (Q7) |
| Compatibility | Latest 2 versions of Chrome, Edge, Firefox and Safari (Q2) |

## PBIs
The harness opens one issue for each row after this brief is merged. A person starts a PBI with the `ready` label.
The table holds new work only. Catalog (issue #1) and cart (issue #2) have no row, so the harness does not open them again (Q5).

| ID | Title | Summary | Priority | Depends on |
|---|---|---|---|---|
| P-01 | Checkout and place order | A guest shopper enters made-up delivery details, reviews the cart and places an order, with old orders deleted after 30 days (Q3, Q7). | high | P-04 |
| P-02 | Pay with test payment | A shopper pays an order with a simulated payment and sees success or failure (Q4). | high | P-01 |
| P-03 | View an order | A shopper opens an order without sign-in and sees its products, total and payment state (Q2, Q3). | medium | P-01 |
| P-04 | Foundation: deployment base | The deployment base: the environment of the architecture, a deploy command with a smoke test, and one thin page that is deployed and loads. No shop features (Q5, Q6). | high | none |

## Risks
- The quality report of issue #2 has no evidence for the performance target, the ZAP scan or browsers other than Chrome.
- Checkout changes stock. The existing design reads stock but does not reduce it for a cart.
- A viewer can type real personal data, although the notice asks for made-up data.
- Without sign-in, another person can guess an order address if the order reference is weak.

## Open questions
### Q1. What result shows that the project is a success?
Why it matters: It sets the goals.

| Option | Result | Cost |
|---|---|---|
| A. Demo of the full purchase journey | A viewer goes from product list to order in 3 minutes or less | No sales data |
| B. Pilot with real shoppers | 50 real orders in the first month | Real payment, support and legal work |
| C. Code reference only | 80% or more line coverage on all code | No demo goal for the journey |

Default used: A
Why the default: The mission says "sample", so a complete demo is the most direct proof.
Reviewer action: choose A, B or C

### Q2. Who uses ShopLite, and on which devices?
Why it matters: It sets the users, the screens and the sign-in work.

| Option | Result | Cost |
|---|---|---|
| A. Guest shoppers, web, width 360 px or more | One web application for phone and desktop | No order history per person |
| B. Shoppers with accounts, web | Order history per person | Sign-in, passwords and more personal data |
| C. Native mobile apps and web | An application experience on phones | Two more code bases |

Default used: A
Why the default: The existing cart works without sign-in, and a sample needs no accounts.
Reviewer action: choose A, B or C

### Q3. What must the first release include?
Why it matters: It sets the MVP cut and the PBI table.

| Option | Result | Cost |
|---|---|---|
| A. Add checkout, test payment and order view | The shortest complete purchase journey | 3 PBIs; no search and no admin screens |
| B. A, plus text search and sort | Shoppers find products faster | 2 more PBIs |
| C. B, plus accounts and product admin | A fuller shop | About 4 more PBIs than A |

Default used: A
Why the default: Catalog and cart exist, so checkout, payment and order view close the journey.
Reviewer action: choose A, B or C

### Q4. How does a shopper pay?
Why it matters: It sets the payment scope, the security work and the external systems.

| Option | Result | Cost |
|---|---|---|
| A. Simulated payment inside ShopLite | Success and failure paths with no money | Does not prove a provider connection |
| B. Test mode of a payment provider | A realistic provider connection | Provider account, secret keys and network access |
| C. Real payment | Real sales | Fees, legal duties and card security rules |

Default used: A
Why the default: A sample needs the payment step, but it does not need money or secret keys.
Reviewer action: choose A, B or C

### Q5. Which limits apply to deadline, budget, team and existing systems?
Why it matters: It sets the plan and whether the project keeps the existing work.

| Option | Result | Cost |
|---|---|---|
| A. Keep catalog and cart; end by 2027-03-31 | Current team and one host; no paid services | The existing design limits new choices |
| B. Keep catalog and cart; end by 2026-12-31 | An earlier demo | 25 days; high risk of cut tests |
| C. Build all parts again | A free choice of design | Repeats the catalog and cart work |

Default used: A
Why the default: The work exists, and the mission gives no date that needs a faster plan.
Reviewer action: choose A, B or C

### Q6. Which quality level must the release meet?
Why it matters: It sets the quality targets and the test effort.

| Option | Result | Cost |
|---|---|---|
| A. Sample level | 99.0% monthly uptime; p95 500 ms at 50 requests/s; ASVS level 1 | One host; short outages are possible |
| B. Production level | 99.9% monthly uptime; p95 300 ms at 200 requests/s; ASVS level 2 | Second host, database server, monitoring |
| C. Demo only | No uptime target; p95 2 s at 5 requests/s; ASVS level 1 | Weak proof of quality |

Default used: A
Why the default: It keeps the catalog speed target and needs no new infrastructure.
Reviewer action: choose A, B or C

### Q7. Which personal data does ShopLite keep at checkout?
Why it matters: It sets the data protection work and the legal risk.

| Option | Result | Cost |
|---|---|---|
| A. Made-up data only; delete orders after 30 days | A clear notice and low risk | A cleanup job |
| B. Real data; delete orders after 90 days | Real people can try the shop | Consent, privacy notice and deletion requests |
| C. Store no personal data | No data protection risk | Checkout has no delivery details step |

Default used: A
Why the default: The journey looks real, and no real person needs to give data.
Reviewer action: choose A, B or C
