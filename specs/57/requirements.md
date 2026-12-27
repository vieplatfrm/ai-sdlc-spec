---
artifact: requirements
pbi: 57
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  project:brief.md: 87582c04d29528ec80f7a7cae7032600be699df7
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: A (default)
template: requirements
section_lines:
  User stories: 30
  Definition of Ready: 12
  Context: 20
  Requirements: 40
  Scenarios: 120
  Business rules: 20
  Quality requirements: 15
  Open questions: 60
no_na:
  - Summary
  - Problem
  - Scope
  - User stories
  - Requirements
  - Scenarios
  - Quality requirements
---

# Requirements: View an order

## Summary
A guest shopper opens an order with its reference, without sign-in. The page shows the products, the total and the payment state. The system must not show an order to a person who does not know the reference.

## Problem
The shop places orders (P-01) and will take test payments (P-02). A shopper cannot see an order again after the confirmation page. The purchase journey of goal G-01 has no proof step. The shop has no sign-in (Q2), so the order reference is the only key. A weak reference lets another person guess an order address (brief risk).

## Value
- A shopper sees the order in 1 page load, with 0 sign-in steps.
- A person who guesses an order address gets 0 orders (reference of 128 bits or more, from P-01).
- The page supports G-02: the acceptance scenarios of the purchase journey can check the order and its payment state.

## Scope
- An order page that a shopper opens by order reference, without sign-in.
- Show of order lines (name, unit price, quantity, line total), total and payment state.
- Not-found result for an unknown, malformed or deleted order reference.
- Layout for screens 360 px wide or more.

## Out of scope
- Create the order, reference and 30-day deletion (P-01).
- Pay an order and change the payment state (P-02).
- Order list, order history, search and sign-in (Q2, Q3).
- Delivery, email, refunds and tax calculation (Q3).
- Edit or cancel an order.

## User stories
| ID | As a | I want | So that |
|---|---|---|---|
| US-01 | guest shopper | to open my order with its reference, without sign-in | I can see my order again at any time |
| US-02 | guest shopper | to see the products, the total and the payment state of the order | I know what I bought, what it costs and if it is paid |
| US-03 | guest shopper | a clear message when the order does not exist | I know to check the reference |
| US-04 | guest shopper | other people not to find my order by guessing | my order stays private |

## Definition of Ready
- [x] Each story passes INVEST.
- [x] Scope and out of scope are clear.
- [x] Every open question has a default.

## Context
N/A: One actor (the guest shopper) reads one order in the existing web application. A diagram adds no information.

## Requirements
One statement per requirement. Use "shall". Use measurable values.

| ID | Requirement | Story |
|---|---|---|
| REQ-01 | The system shall show an order page for an order reference, without sign-in, when the order exists. | US-01 |
| REQ-02 | The system shall show on the order page the order reference, and for each order line the name, unit price, quantity and line total, as stored at placement, with 2 decimal places and the currency code. | US-02 |
| REQ-03 | The system shall show on the order page the total of the order, with 2 decimal places and the currency code. | US-02 |
| REQ-04 | The system shall show on the order page the payment state of the order, as one of "unpaid", "paid" or "failed" (Q1: A). | US-02 |
| REQ-05 | The system shall show the payment state that is stored at the time of the request, with no cached value older than 0 seconds. | US-02 |
| REQ-06 | The system shall answer an unknown, malformed or deleted order reference with HTTP status 404 and the message "Order not found". | US-03 |
| REQ-07 | The system shall give the same 404 response, with the same message and body, for an unknown reference and for a malformed reference. | US-04 |
| REQ-08 | The system shall not show the delivery details on the order page (Q2: A). | US-04 |
| REQ-09 | The system shall not change an order, its stock or its payment state when a shopper opens the order page. | US-01 |
| REQ-10 | The system shall show the order page on a screen 360 px wide or more, with no horizontal scroll. | US-01, US-02 |
| REQ-11 | The system shall send the header "X-Robots-Tag: noindex" and "Cache-Control: no-store" with each order page response. | US-04 |

## Scenarios
"Mug" costs 9.50 EUR. Order "ORD-A" has 2 "Mug", total 19.00 EUR and payment state "unpaid", unless a step says otherwise.

```gherkin
Feature: View an order

  @REQ-01
  Scenario: Open an order without sign-in
    Given order "ORD-A" exists
    And the shopper is not signed in
    When the shopper opens the order page with the reference of "ORD-A"
    Then the shop shows the order page with HTTP status 200

  @REQ-02
  Scenario: Order lines show the placement price
    Given order "ORD-A" exists
    And the catalog price of "Mug" changed to 12.00 EUR after the order
    When the shopper opens the order page of "ORD-A"
    Then the page shows the order reference
    And the page shows "Mug", "9.50 EUR", quantity 2 and line total "19.00 EUR"

  @REQ-03
  Scenario: Order total
    Given order "ORD-A" exists
    When the shopper opens the order page of "ORD-A"
    Then the page shows the total "19.00 EUR"

  @REQ-04
  Scenario Outline: Payment state
    Given order "ORD-A" has the payment state "<state>"
    When the shopper opens the order page of "ORD-A"
    Then the page shows the payment state "<state>"
    Examples:
      | state  |
      | unpaid |
      | paid   |
      | failed |

  @REQ-05
  Scenario: Payment state is current
    Given the shopper opened the order page of "ORD-A" with the state "unpaid"
    And the payment state of "ORD-A" changed to "paid"
    When the shopper opens the order page of "ORD-A" again
    Then the page shows the payment state "paid"

  @REQ-06
  Scenario Outline: Order not found
    When the shopper opens the order page with the reference "<reference>"
    Then the shop answers with HTTP status 404
    And the page shows "Order not found"
    Examples:
      | reference                                  |
      | a valid reference that no order has        |
      | abc                                        |
      | (200 characters)                           |
      | the reference of an order deleted at 30 days |

  @REQ-07
  Scenario: Unknown and malformed references look the same
    When the shopper opens the order page with an unknown valid reference
    And the shopper opens the order page with the reference "abc"
    Then both responses have the same status, message and body

  @REQ-08
  Scenario: No delivery details on the page
    Given order "ORD-A" has the delivery street "1 Test Road"
    When the shopper opens the order page of "ORD-A"
    Then the page does not show "1 Test Road"
    And the page does not show the full name, city, postal code or country of the order

  @REQ-09
  Scenario: Opening the page changes nothing
    Given order "ORD-A" exists and the stock of "Mug" is 3
    When the shopper opens the order page of "ORD-A" 5 times
    Then the order, the payment state and the stock of "Mug" are the same as before

  @REQ-10
  Scenario: Narrow screen
    Given order "ORD-A" exists
    When the shopper opens the order page of "ORD-A" on a screen 360 px wide
    Then the page has no horizontal scroll

  @REQ-11
  Scenario: Privacy headers
    Given order "ORD-A" exists
    When the shopper opens the order page of "ORD-A"
    Then the response has the header "X-Robots-Tag: noindex"
    And the response has the header "Cache-Control: no-store"
```

## Business rules
| ID | Rule |
|---|---|
| BR-01 | The order reference is the only key to an order. It comes from P-01 and has 128 bits or more from a secure random generator. |
| BR-02 | P-01 deletes an order 30 days after creation. After that, the order page answers "Order not found" (Q7). |
| BR-03 | Order data is made-up data only (Q7). |
| BR-04 | Only P-02 changes the payment state. This PBI only reads it. |

## Quality requirements
ISO/IEC 25010:2023. Give a measurable target or `N/A: <reason>`.

| Characteristic | Target |
|---|---|
| Functional suitability | 11 of 11 requirements pass their scenarios; 0 wrong totals against the stored order. |
| Performance efficiency | p95 500 ms or less at 50 requests/s with 10,000 products (brief). |
| Compatibility | Latest 2 versions of Chrome, Edge, Firefox and Safari (brief). |
| Interaction capability | Works at 360 px width with no horizontal scroll; the not-found page gives 1 next step (check the reference). |
| Reliability | Availability 99.0% each month on one host (brief); a read error shows a retry message, not a partial order. |
| Security | OWASP ASVS 5.0 level 1 (brief); 0 order data for a wrong reference; 0 difference between unknown and malformed responses. |
| Maintainability | N/A: no new quality target for this PBI; the project rules apply. |
| Flexibility | N/A: one page with one fixed input; no configuration is needed. |
| Safety | N/A: the application has no physical harm risk. |

## Open questions
### Q1. Which payment states does the order page show?
Why it matters: P-02 is not specified yet. The page must show a state that P-02 can set.

| Option | Result | Cost |
|---|---|---|
| A. "unpaid", "paid", "failed" | Covers P-01 start state and the success and failure paths of P-02 | P-02 must use these 3 names |
| B. Only "unpaid" and "paid" | Simpler page | A failed payment shows as "unpaid" |

Default used: A
Why the default: The brief says P-02 shows success or failure (Q4).
Reviewer action: choose A or B

### Q2. Does the order page show the delivery details?
Why it matters: The page has no sign-in. Delivery details are personal data, even when made-up.

| Option | Result | Cost |
|---|---|---|
| A. Do not show them | Less data leaks if a reference leaks | A shopper cannot check the address |
| B. Show them | A shopper can check the address | More data at risk without sign-in |

Default used: A
Why the default: The PBI lists products, total and payment state only. Data protection (Q7) favors less data.
Reviewer action: choose A or B

### Q3. Which address form does the order page use?
Why it matters: It sets how a shopper opens the order and what P-01 must give.

| Option | Result | Cost |
|---|---|---|
| A. One page address with the reference, for example `/orders/<reference>` | The confirmation page of P-01 can link to it | Design (SA) sets the exact path |
| B. A form where the shopper types the reference | A shopper can find an order from a note | One more screen and one more error case |

Default used: A
Why the default: The PBI says "opens an order". A direct address is the smallest change.
Reviewer action: choose A or B
