---
artifact: requirements
pbi: 55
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

# Requirements: Checkout and place order

## Summary
A guest shopper reviews the cart, enters made-up delivery details and places an order. The system keeps the order and reduces stock in one step. The system deletes each order 30 days after it is created.

## Problem
The shop has a catalog and a cart, but a shopper cannot turn a cart into an order. The purchase journey of goal G-01 stops at the cart. The cart does not reduce stock, so two shoppers can buy the last item. The project must also protect data: a viewer can type real personal data, and the brief asks for made-up data only (Q7).

## Value
- A viewer goes from cart to placed order in 60 seconds or less. This supports G-01 (3 minutes from product list to paid order).
- The order has 0 oversold items: stock never goes below 0.
- The system keeps 0 orders older than 30 days (Q7).

## Scope
- Checkout page with cart review and a notice for made-up data.
- Delivery details form with validation.
- Place the order: order record, price snapshot, stock reduction, order reference.
- Order confirmation with the order reference.
- Deletion of orders 30 days after creation.

## Out of scope
- Payment (P-02) and order view by reference (P-03).
- Accounts, sign-in and order history per person.
- Delivery, email, refunds and tax calculation.
- Changes to the catalog and the cart, except that the cart is emptied after an order.

## User stories
| ID | As a | I want | So that |
|---|---|---|---|
| US-01 | guest shopper | to review my cart on a checkout page | I know what I order and the total I pay |
| US-02 | guest shopper | to enter delivery details after a notice for made-up data | I give only made-up data and the order has an address |
| US-03 | guest shopper | to place the order and get an order reference | I have proof of the order and can pay it later |
| US-04 | guest shopper | to place an order only when stock and prices are current | I do not buy an item that is gone or at a wrong price |
| US-05 | guest shopper | the shop to delete my order after 30 days | my details do not stay in the shop |

## Definition of Ready
- [x] Each story passes INVEST.
- [x] Scope and out of scope are clear.
- [x] Every open question has a default.

## Context
N/A: One actor (the guest shopper) uses the existing web application. A diagram adds no information.

## Requirements
One statement per requirement. Use "shall". Use measurable values.

| ID | Requirement | Story |
|---|---|---|
| REQ-01 | The system shall show on the checkout page each cart line with name, unit price, quantity and line total, and the cart total, with 2 decimal places and the currency code. | US-01 |
| REQ-02 | The system shall reject checkout when the cart has 0 cart lines, and show the message "Your cart is empty". | US-01 |
| REQ-03 | The system shall show the notice "Enter made-up data only. ShopLite deletes orders after 30 days." above the delivery form before the shopper can place an order. | US-02 |
| REQ-04 | The system shall ask for the delivery details full name, street, city, postal code and country, and require a value for each field. | US-02 |
| REQ-05 | The system shall reject a delivery field that is empty after trimming spaces, or longer than 100 characters, create no order, keep the other entered values and show an error message at the field (Q2: A). | US-02 |
| REQ-06 | The system shall create one order with a unique order reference, the delivery details, the cart lines with name, unit price and quantity as at placement, the total and the payment state "unpaid" when the shopper places a valid order. | US-03 |
| REQ-07 | The system shall create the order reference from at least 128 bits of output of a secure random generator. | US-03 |
| REQ-08 | The system shall reduce the stock of each ordered product by the ordered quantity in the same atomic operation that creates the order (Q1: A). | US-03, US-04 |
| REQ-09 | The system shall reject the order, create no order and change no stock when the quantity of any cart line is larger than the available stock, and show the message "Only N available" for that line, where N is the available stock. | US-04 |
| REQ-10 | The system shall accept only one of two orders that compete for the last stock of a product, and reject the other with the message "Only N available". | US-04 |
| REQ-11 | The system shall reject the order, create no order and show the message "Product not available" when a cart line has a product that the data source no longer has. | US-04 |
| REQ-12 | The system shall reject the order, create no order and show the current total with the message "Prices changed. Review your cart" when the total at placement differs from the total that the shopper saw. | US-04 |
| REQ-13 | The system shall create at most 1 order for repeated submits of the same checkout form (same checkout token). | US-03 |
| REQ-14 | The system shall empty the cart and show the order reference and the total after the order is created. | US-03 |
| REQ-15 | The system shall keep the cart, create no order, change no stock and show the message "Order not placed. Try again" when an error stops the placement. | US-03 |
| REQ-16 | The system shall delete each order, with its delivery details, 30 days after its creation, and run the check at least once every 24 hours (Q7). | US-05 |
| REQ-17 | The system shall let a shopper complete checkout without sign-in, on a screen 360 px wide or more, with no horizontal scroll. | US-01, US-02, US-03 |

## Scenarios
"Mug" costs 9.50 EUR and has a stock of 5, unless a step says otherwise.

```gherkin
Feature: Checkout and place order

  @REQ-01
  Scenario: Review the cart at checkout
    Given a cart with 2 "Mug"
    When the shopper opens the checkout page
    Then the page shows "Mug", "9.50 EUR", quantity 2, line total "19.00 EUR", cart total "19.00 EUR"

  @REQ-02
  Scenario: Empty cart
    Given an empty cart
    When the shopper opens the checkout page
    Then the shop shows "Your cart is empty"
    And the shopper cannot place an order

  @REQ-03
  Scenario: Notice for made-up data
    Given a cart with 1 "Mug"
    When the shopper opens the checkout page
    Then the page shows "Enter made-up data only. ShopLite deletes orders after 30 days." above the delivery form

  @REQ-04
  Scenario: Delivery form fields
    Given a cart with 1 "Mug"
    When the shopper opens the checkout page
    Then the form asks for full name, street, city, postal code and country
    And each field is required

  @REQ-05
  Scenario Outline: Reject an invalid delivery field
    Given a cart with 1 "Mug"
    And the shopper filled all fields except "<field>", which holds "<value>"
    When the shopper places the order
    Then the shop creates no order and shows an error at "<field>"
    And the other fields keep their values
    Examples:
      | field       | value               |
      | full name   |                     |
      | city        | (3 spaces)          |
      | street      | (101 characters)    |
      | country     |                     |

  @REQ-06
  Scenario: Place a valid order
    Given a cart with 2 "Mug"
    And valid delivery details
    When the shopper places the order
    Then the shop creates 1 order with the delivery details
    And the order has "Mug", unit price "9.50 EUR", quantity 2 and total "19.00 EUR"
    And the payment state of the order is "unpaid"

  @REQ-07
  Scenario: Order reference is random
    When the shop creates 1000 orders
    Then each order reference holds at least 128 bits from a secure random generator

  @REQ-08
  Scenario: Stock goes down with the order
    Given a cart with 2 "Mug"
    When the shopper places a valid order
    Then the stock of "Mug" is 3

  @REQ-09
  Scenario: Quantity above stock at placement
    Given a cart with 4 "Mug"
    And the stock of "Mug" fell to 3 after the shopper opened checkout
    When the shopper places a valid order
    Then the shop creates no order
    And the shop shows "Only 3 available" on the line of "Mug"
    And the stock of "Mug" is 3

  @REQ-10
  Scenario: Two shoppers buy the last item
    Given the stock of "Mug" is 1
    And shopper A and shopper B each have 1 "Mug" in the cart
    When both shoppers place a valid order at the same time
    Then the shop creates 1 order and rejects the other with "Only 0 available"

  @REQ-11
  Scenario: Product no longer exists
    Given a cart with 1 "Mug"
    And the data source no longer has "Mug"
    When the shopper places a valid order
    Then the shop creates no order
    And the shop shows "Product not available"

  @REQ-12
  Scenario: Price changed after review
    Given a cart with 1 "Mug" and the shopper saw the total "9.50 EUR"
    And the price of "Mug" changed to 10.00 EUR
    When the shopper places a valid order
    Then the shop creates no order and shows "Prices changed. Review your cart" and "10.00 EUR"

  @REQ-13
  Scenario: Repeated submit
    Given a cart with 1 "Mug" and valid delivery details
    When the shopper submits the same checkout form 2 times
    Then the shop creates 1 order
    And the stock of "Mug" goes down by 1 only

  @REQ-14
  Scenario: Confirmation after the order
    Given a cart with 2 "Mug"
    When the shopper places a valid order
    Then the shop shows the order reference and the total "19.00 EUR"
    And the cart has 0 cart lines

  @REQ-15
  Scenario: Error while placing the order
    Given a cart with 2 "Mug"
    And the data store fails during placement
    When the shopper places a valid order
    Then the shop creates no order
    And the stock of "Mug" is 5
    And the cart keeps 2 "Mug"
    And the shop shows "Order not placed. Try again"

  @REQ-16
  Scenario Outline: Delete old orders
    Given an order that is <age> days old
    When the cleanup check runs
    Then the order is kept: <kept>
    Examples:
      | age | kept  |
      | 29  | true  |
      | 30  | false |
      | 31  | false |

  @REQ-17
  Scenario: Checkout on a small screen without sign-in
    Given a guest shopper with a cart and a screen 360 px wide
    When the shopper completes checkout
    Then the shopper does not sign in and no page needs horizontal scroll
```

## Business rules
| ID | Rule |
|---|---|
| BR-01 | The shop uses the current price of the data source at placement. The order keeps this price. Later price changes do not change the order. |
| BR-02 | An order starts with the payment state "unpaid". PBI P-02 changes the state. |
| BR-03 | The cleanup does not add stock back. |
| BR-04 | The system does not send email. The order reference is shown on screen only. |
| BR-05 | Backups hold no orders (architecture scenario SC-06). |

## Quality requirements
ISO/IEC 25010:2023. Targets use the quality targets of the brief.

| Characteristic | Target |
|---|---|
| Functional suitability | 100% of the scenarios above pass before release (G-02). 0 orders with stock below 0 in 100 competing placements. |
| Performance efficiency | p95 500 ms or less for place order at 50 requests/s with 10,000 products. |
| Compatibility | Latest 2 versions of Chrome, Edge, Firefox and Safari. Screens 360 px wide or more. |
| Interaction capability | A viewer completes checkout in 60 seconds or less. Each field error shows at the field. |
| Reliability | Availability 99.0% each month on one host. 0 partial orders after an error (order and stock change together). |
| Security | OWASP ASVS 5.0 level 1. Order reference has at least 128 bits of random data. The server checks all input and totals. |
| Maintainability | N/A: no extra target for this PBI. The project standards apply. |
| Flexibility | N/A: one environment and one currency. No target for this PBI. |
| Safety | N/A: the shop has no physical harm risk. |

## Open questions
### Q1. When does the stock go down?
Why it matters: It sets the oversell risk and the work for an unpaid order.

| Option | Result | Cost |
|---|---|---|
| A. At order placement | No oversell. Stock is held by the order | An unpaid order holds stock until it is deleted at 30 days |
| B. At payment (P-02) | Unpaid orders hold no stock | Two shoppers can order the last item, and one payment fails |

Default used: A
Why the default: The architecture (SC-02) reduces stock and creates the order in one transaction.
Reviewer action: choose A or B

### Q2. Which delivery details does the shop ask for?
Why it matters: It sets the form and the personal data that the shop keeps.

| Option | Result | Cost |
|---|---|---|
| A. Full name, street, city, postal code, country | A complete made-up address with no contact data | No contact for the shopper |
| B. A, plus email and phone | A realistic form | More personal data. The shop sends no email |

Default used: A
Why the default: It keeps the least personal data (Q7 of the brief) and email is out of scope.
Reviewer action: choose A or B

### Q3. What happens to the stock of an unpaid order that the cleanup deletes?
Why it matters: Stock held by deleted orders could stay lost.

| Option | Result | Cost |
|---|---|---|
| A. Stock does not return | Simple cleanup (BR-03) | A demo catalog can run out of stock |
| B. Stock returns for an unpaid order | Stock stays correct | The cleanup job changes stock and needs more tests |

Default used: A
Why the default: A sample shop with made-up orders needs no stock repair, and the cleanup stays simple.
Reviewer action: choose A or B
