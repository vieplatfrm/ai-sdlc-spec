---
artifact: requirements
pbi: 56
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

# Requirements: Pay with test payment

## Summary
A shopper pays an unpaid order with a simulated payment inside ShopLite and sees success or failure. No money moves and no provider is used. A paid order gets the payment state "paid". A failed payment leaves the order "unpaid" and the shopper can try again.

## Problem
Checkout (P-01) creates an order with the payment state "unpaid", but the shopper cannot pay it. The purchase journey of goal G-01 (product list to paid order in 3 minutes) stops before payment. The brief chose a simulated payment (Q4: A). The shop must show a success path and a failure path. It uses no real money and no secret keys.

## Value
- A viewer goes from placed order to paid order in 30 seconds or less. This supports G-01 (3 minutes in total).
- 100% of paid orders have a payment amount equal to the order total.
- 0 real payment data (card numbers) are kept by the shop.

## Scope
- Payment page for one unpaid order, opened with the order reference.
- Notice that the payment is a test and that no money is taken.
- Choice of the simulated result: success or failure.
- Change of the payment state of the order from "unpaid" to "paid".
- Messages for success, failure, and errors.
- Protection against repeated submits and against paying a paid order.

## Out of scope
- Real money, payment providers, card forms and card data (brief, Q4).
- Order view by reference (P-03). This PBI shows only the result of the payment.
- Checkout and order creation (P-01).
- Refunds, email, receipts, delivery and tax calculation.
- Accounts, sign-in and payment history per person.

## User stories
| ID | As a | I want | So that |
|---|---|---|---|
| US-01 | guest shopper | to open the payment of my unpaid order with its order reference | I know the order and the amount I pay |
| US-02 | guest shopper | to choose a simulated result, success or failure, after a notice for test payment | I see both payment paths and I give no card data |
| US-03 | guest shopper | to see that my order is paid after a successful payment | I know the purchase is complete |
| US-04 | guest shopper | to see a failure message and try again after a failed payment | I can still pay the order |
| US-05 | guest shopper | the shop to pay an order only once and only for its own total | I am not charged twice or for a wrong amount |

## Definition of Ready
- [x] Each story passes INVEST.
- [x] Scope and out of scope are clear.
- [x] Every open question has a default.

## Context
N/A: One actor (the guest shopper) uses the existing web application. No external system exists, because the payment is simulated. A diagram adds no information.

## Requirements
One statement per requirement. Use "shall". Use measurable values.

| ID | Requirement | Story |
|---|---|---|
| REQ-01 | The system shall show the payment page for an order that has the payment state "unpaid", with the order reference, each order line with name, unit price, quantity and line total, and the order total with 2 decimal places and the currency code. | US-01 |
| REQ-02 | The system shall show the message "Order not found" and no payment form when the order reference does not match an order, including an order that the cleanup deleted. | US-01 |
| REQ-03 | The system shall show the notice "Test payment. No money is taken. Do not enter real card data." above the payment choice. | US-02 |
| REQ-04 | The system shall offer exactly 2 simulated results on the payment page: "Simulate success" and "Simulate failure" (Q1: A). | US-02 |
| REQ-05 | The system shall set the payment state of the order to "paid", and keep the amount that equals the order total, when the shopper submits "Simulate success" for an unpaid order. | US-03 |
| REQ-06 | The system shall show the message "Payment successful", the order reference and the paid total after a successful payment. | US-03 |
| REQ-07 | The system shall keep the payment state "unpaid", and show the message "Payment failed. You can try again", when the shopper submits "Simulate failure". | US-04 |
| REQ-08 | The system shall let the shopper submit a payment for the same unpaid order again after a failed payment, with no limit on the number of tries (Q2: A). | US-04 |
| REQ-09 | The system shall not change stock when a payment succeeds or fails. | US-03, US-04 |
| REQ-10 | The system shall reject a payment for an order that has the payment state "paid", change nothing, and show the message "Order is already paid". | US-05 |
| REQ-11 | The system shall record at most 1 successful payment for an order when the shopper submits the same payment form (same payment token) 2 or more times, or when 2 submits arrive at the same time. | US-05 |
| REQ-12 | The system shall take the payment amount from the stored order total on the server. | US-05 |
| REQ-13 | The system shall keep the payment state "unpaid", change nothing and show the message "Payment not completed. Try again" when an error stops the payment. | US-04 |
| REQ-14 | The system shall change the payment state in 1 atomic operation, so that the order never has a state other than "unpaid" or "paid". | US-05 |
| REQ-15 | The system shall let a shopper complete the payment without sign-in, on a screen 360 px wide or more, with no horizontal scroll. | US-01, US-02, US-03 |
| REQ-16 | The system shall show the notice for made-up data and the 30-day deletion on the payment page of an unpaid order. | US-02 |
| REQ-17 | The system shall not ask for a card number, expiry date or security code on the payment page. | US-02 |
| REQ-18 | The system shall ignore any payment amount that the browser sends. | US-05 |

## Scenarios
Order "ORD-A" holds 2 "Mug" at 9.50 EUR. Its total is 19.00 EUR and its payment state is "unpaid", unless a step says otherwise.

```gherkin
Feature: Pay with test payment

  @REQ-01
  Scenario: Open the payment of an unpaid order
    Given the order "ORD-A" is unpaid
    When the shopper opens the payment page with the reference of "ORD-A"
    Then the page shows the reference, "Mug", "9.50 EUR", quantity 2, line total "19.00 EUR" and order total "19.00 EUR"

  @REQ-02
  Scenario Outline: Order not found
    Given <situation>
    When the shopper opens the payment page with that reference
    Then the shop shows "Order not found"
    And the page has no payment form
    Examples:
      | situation                                          |
      | a reference that matches no order                  |
      | an order that the cleanup deleted after 30 days    |

  @REQ-03
  Scenario: Notice for test payment and no card data
    Given the order "ORD-A" is unpaid
    When the shopper opens the payment page
    Then the page shows "Test payment. No money is taken. Do not enter real card data." above the payment choice

  @REQ-17
  Scenario: No card data fields
    Given the order "ORD-A" is unpaid
    When the shopper opens the payment page
    Then the page has no field for card number, expiry date or security code

  @REQ-04
  Scenario: Two simulated results
    Given the order "ORD-A" is unpaid
    When the shopper opens the payment page
    Then the page offers "Simulate success" and "Simulate failure"
    And the page offers no other payment choice

  @REQ-05
  Scenario: Successful payment
    Given the order "ORD-A" is unpaid
    When the shopper submits "Simulate success"
    Then the payment state of "ORD-A" is "paid"
    And the paid amount is "19.00 EUR"

  @REQ-06
  Scenario: Success message
    Given the order "ORD-A" is unpaid
    When the shopper submits "Simulate success"
    Then the shop shows "Payment successful", the reference of "ORD-A" and "19.00 EUR"

  @REQ-07
  Scenario: Failed payment
    Given the order "ORD-A" is unpaid
    When the shopper submits "Simulate failure"
    Then the payment state of "ORD-A" is "unpaid"
    And the shop shows "Payment failed. You can try again"

  @REQ-08
  Scenario: Try again after a failure
    Given the shopper submitted "Simulate failure" 3 times for "ORD-A"
    When the shopper submits "Simulate success"
    Then the payment state of "ORD-A" is "paid"

  @REQ-09
  Scenario Outline: Payment does not change stock
    Given the stock of "Mug" is 3
    And the order "ORD-A" is unpaid
    When the shopper submits "<result>"
    Then the stock of "Mug" is 3
    Examples:
      | result           |
      | Simulate success |
      | Simulate failure |

  @REQ-10
  Scenario: Pay a paid order
    Given the order "ORD-A" has the payment state "paid"
    When the shopper submits "Simulate success"
    Then the shop shows "Order is already paid"
    And the payment state of "ORD-A" stays "paid"

  @REQ-11
  Scenario Outline: Repeated or parallel submit
    Given the order "ORD-A" is unpaid
    When the shopper submits "Simulate success" <how>
    Then the shop records 1 successful payment for "ORD-A"
    Examples:
      | how                                       |
      | 2 times with the same payment token       |
      | 2 times at the same time                  |

  @REQ-12
  Scenario: Amount comes from the stored total
    Given the order "ORD-A" is unpaid
    When the shopper submits "Simulate success"
    Then the paid amount of "ORD-A" is the stored order total "19.00 EUR"

  @REQ-18
  Scenario: Browser sends a wrong amount
    Given the order "ORD-A" is unpaid
    When the shopper submits "Simulate success" with the amount "1.00 EUR"
    Then the paid amount of "ORD-A" is "19.00 EUR"

  @REQ-13
  Scenario: Error during payment
    Given the order "ORD-A" is unpaid
    And the data store fails during the payment
    When the shopper submits "Simulate success"
    Then the payment state of "ORD-A" is "unpaid"
    And the shop shows "Payment not completed. Try again"

  @REQ-14
  Scenario: No partial payment state
    Given the order "ORD-A" is unpaid
    And the data store fails during the payment
    When the shopper submits "Simulate success"
    Then the payment state of "ORD-A" is "unpaid" and not any other value

  @REQ-15
  Scenario: Pay on a small screen without sign-in
    Given a guest shopper with the unpaid order "ORD-A" and a screen 360 px wide
    When the shopper completes the payment
    Then the shopper does not sign in and no page needs horizontal scroll

  @REQ-16
  Scenario: Notice for made-up data on the payment page
    Given the order "ORD-A" is unpaid
    When the shopper opens the payment page
    Then the page shows "Enter made-up data only. ShopLite deletes orders after 30 days."
```

## Business rules
| ID | Rule |
|---|---|
| BR-01 | The payment is simulated inside ShopLite. No money moves and no external system is called (brief, Q4: A). |
| BR-02 | The payment state has 2 values: "unpaid" and "paid". Only a successful payment changes "unpaid" to "paid". |
| BR-03 | A paid order never returns to "unpaid" in this PBI. Refunds are out of scope. |
| BR-04 | The payment amount is always the order total of P-01. The order keeps the price from placement. |
| BR-05 | The stock goes down at order placement (P-01, Q1: A). Payment does not change stock. |
| BR-06 | The cleanup of P-01 deletes a paid order and an unpaid order 30 days after creation. |
| BR-07 | The shop knows an order only by its order reference. A person who knows the reference can pay the order. |

## Quality requirements
ISO/IEC 25010:2023. Targets use the quality targets of the brief.

| Characteristic | Target |
|---|---|
| Functional suitability | 100% of the scenarios above pass before release (G-02). 0 orders with the state "paid" and an amount that differs from the total in 100 payments. |
| Performance efficiency | p95 500 ms or less for submit payment at 50 requests/s with 10,000 products. |
| Compatibility | Latest 2 versions of Chrome, Edge, Firefox and Safari. Screens 360 px wide or more. |
| Interaction capability | A viewer pays an order in 30 seconds or less from the payment page. The result message shows on the same page flow with no extra step. |
| Reliability | Availability 99.0% each month on one host. 0 orders with a partial payment state after an error. |
| Security | OWASP ASVS 5.0 level 1. The server checks the amount and the state. The shop keeps 0 card numbers. Repeated submits record 1 payment. |
| Maintainability | N/A: no extra target for this PBI. The project standards apply. |
| Flexibility | N/A: one environment, one currency and one simulated payment method. No target for this PBI. |
| Safety | N/A: the shop has no physical harm risk. |

## Open questions
### Q1. How does the shopper choose the result of the simulated payment?
Why it matters: It sets the payment screen, the test effort and how much payment data the shop handles.

| Option | Result | Cost |
|---|---|---|
| A. Two buttons: "Simulate success" and "Simulate failure" | Both paths are easy to show. The shop handles no card data | Less like a real payment form |
| B. A test card form with fixed test numbers | A realistic form | The shop handles card-like data. A viewer can type a real card number |
| C. A random result | No choice for the shopper | Not repeatable. Hard to test and to demo |

Default used: A
Why the default: It keeps the data protection target (made-up data only) and makes the demo and the tests repeatable.
Reviewer action: choose A, B or C

### Q2. How many times can a shopper try again after a failed payment?
Why it matters: It sets the failure path and the state of the order.

| Option | Result | Cost |
|---|---|---|
| A. No limit. The order stays "unpaid" | Simple. The shopper can always pay | A viewer can try many times, which is harmless with no money |
| B. A limit of 3 tries, then the order is "failed" | Shows a final failure | A third payment state and more tests |

Default used: A
Why the default: The order has only 2 payment states (BR-02), and no money is at risk.
Reviewer action: choose A or B

### Q3. How does the shopper reach the payment page?
Why it matters: P-01 shows the order reference but does not link to payment. The link sets the work in both PBIs.

| Option | Result | Cost |
|---|---|---|
| A. The shopper opens the payment page with the order reference. P-01 may link to it | This PBI does not change P-01 | The shopper needs the reference or the link |
| B. P-01 sends the shopper to payment after the order | A short journey | A change to P-01 that is already specified |

Default used: A
Why the default: It keeps the PBIs independent. The architecture can decide where the link is, and a follow-up PBI can change P-01.
Reviewer action: choose A or B
