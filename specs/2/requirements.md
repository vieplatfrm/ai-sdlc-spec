---
artifact: requirements
pbi: 2
status: approved
harness_version: 1.10.0
template_version: 1.1.0
upstream:
  product.md: 90f9b40c40d32882830ea9c317829db836e8ac19
decisions:
  Q1: "B (reviewer manhnd1105, PR #42)"
  Q2: A (default)
  Q3: A (default)
  Q4: A (default)
  Q5: A (default)
  Q6: A (default)
template: requirements
section_lines:
  Context: 20
  Requirements: 40
  Scenarios: 120
  Business rules: 20
  Quality requirements: 15
  Open questions: 60
no_na:
  - Summary
  - Requirements
  - Scenarios
  - Quality requirements
---

# Requirements: Shopping cart

## Summary
A shopper adds, changes and removes products in a cart without sign-in, and sees the total. The system rejects a quantity above the available stock and flags cart lines that the stock no longer covers.

## Context
The actor is the shopper. The system uses an existing source of product, price and stock data (product Q6: A). The browser of the shopper keeps the cart (product Q1: A). A cart line is one product with its quantity.

![Context](diagrams/ba-context.svg)

## Requirements

| ID | Requirement | Story |
|---|---|---|
| REQ-01 | The system shall add a product to the cart with the quantity that the shopper gives, or with quantity 1 when the shopper gives none. | US-01 |
| REQ-02 | The system shall increase the quantity of the existing cart line when the shopper adds a product that is already in the cart. | US-01 |
| REQ-03 | The system shall show the name, unit price, quantity and line total of each cart line for an available product. | US-01, US-04 |
| REQ-04 | The system shall keep the cart without sign-in after a page reload and after a browser restart in the same browser. | US-01 |
| REQ-05 | The system shall delete a cart 30 days after the last change to the cart (Q3: A). | US-01 |
| REQ-06 | The system shall reject an add of a new product when the cart already has 50 cart lines, and show the message "Cart is full" (Q2: A). | US-01 |
| REQ-07 | The system shall set the quantity of a cart line to the whole number of 1 or more that the shopper gives, within the available stock. | US-02 |
| REQ-08 | The system shall reject a quantity that is not a whole number of 1 or more, except 0 for an existing cart line (REQ-23), keep the cart unchanged and show the message "Enter a whole number of 1 or more". | US-01, US-02 |
| REQ-09 | The system shall remove a cart line when the shopper removes the product. | US-03 |
| REQ-10 | The system shall show the message "Your cart is empty" and the total 0.00 when the cart has 0 cart lines. | US-03, US-04 |
| REQ-11 | The system shall show the cart total as the sum of current unit price times quantity for all cart lines with an available product. | US-04 |
| REQ-12 | The system shall show each unit price, line total and cart total with 2 decimal places and the currency code. | US-04 |
| REQ-13 | The system shall use the price and stock values that the data source holds at the time of each cart open or cart change. | US-04, US-05 |
| REQ-14 | The system shall reject an add or a quantity change that gives a line quantity larger than the available stock, and keep the cart unchanged. | US-05 |
| REQ-15 | The system shall show the message "Only N available", where N is the available stock, when it rejects a quantity because of stock. | US-05 |
| REQ-16 | The system shall flag each cart line with a quantity larger than the available stock, and show the available stock, when the cart opens or changes. | US-05 |
| REQ-17 | The system shall keep the quantity of a flagged cart line until the shopper changes or removes the line. | US-05 |
| REQ-18 | The system shall show the message "Product not available" on the line of a product that the data source no longer has, and keep the line until the shopper removes it (Q4: A). | US-03, US-04 |
| REQ-19 | The system shall reject an add or a quantity change to 1 or more when the data source gives no answer in 3 seconds, keep the cart unchanged and show the message "Cart not changed. Try again" (Q5: A). | US-01, US-02, US-05 |
| REQ-20 | The system shall show the message "Prices and stock are not available" and no totals when the cart opens and the data source gives no answer in 3 seconds (Q5: A). | US-04 |
| REQ-21 | The system shall apply each change from any tab of the same browser to the latest stored cart. | US-01, US-02, US-03 |
| REQ-22 | The system shall show the updated cart lines and cart total after each add, quantity change or removal, without a page reload by the shopper. | US-04 |
| REQ-23 | The system shall remove a cart line when the shopper sets the quantity of the line to 0 (Q1: B). | US-02, US-03 |

## Scenarios
Each scenario has the tag of the requirement it proves. "Mug" costs 9.50 EUR and has a stock of 5, unless a step says otherwise.

```gherkin
Feature: Shopping cart
  @REQ-01
  Scenario Outline: Add a product
    Given an empty cart
    When the shopper adds "Mug" with <given>
    Then the cart has "Mug" with quantity <quantity>
    Examples:
      | given       | quantity |
      | no quantity | 1        |
      | quantity 3  | 3        |
  @REQ-02 @REQ-03
  Scenario: Add a product that is in the cart
    Given the cart has 2 "Mug"
    When the shopper adds 1 "Mug"
    Then the cart has one line "Mug", "9.50 EUR", quantity 3, line total "28.50 EUR"
  @REQ-04
  Scenario: The cart stays after a browser restart
    Given the cart has 2 "Mug"
    When the shopper restarts the same browser and opens the cart
    Then the cart has 2 "Mug"
  @REQ-05
  Scenario: An old cart is deleted
    Given the last cart change was 30 days ago
    When the shopper opens the cart
    Then the cart is empty
  @REQ-06
  Scenario: The cart is full
    Given the cart has 50 cart lines without "Mug"
    When the shopper adds "Mug"
    Then the shopper sees "Cart is full" and the cart has 50 cart lines
  @REQ-07 @REQ-22
  Scenario: Change a quantity up to the stock
    Given the shopper sees a cart with 2 "Mug"
    When the shopper sets the quantity to 5
    Then the shopper sees quantity 5 and total "47.50 EUR" without a page reload
  @REQ-08
  Scenario Outline: Reject an invalid quantity
    Given the cart has 2 "Mug"
    When the shopper sets the quantity to "<value>"
    Then the cart has 2 "Mug" and the shopper sees "Enter a whole number of 1 or more"
    Examples:
      | value |
      | -1    |
      | 1.5   |
      | abc   |
  @REQ-08
  Scenario: Reject an add with quantity 0
    Given an empty cart
    When the shopper adds "Mug" with quantity 0
    Then the cart is empty and the shopper sees "Enter a whole number of 1 or more"
  @REQ-23
  Scenario: Set a quantity to 0
    Given the cart has 2 "Mug" and 1 "Pan"
    When the shopper sets the quantity of "Mug" to 0
    Then the cart has only "Pan"
  @REQ-09 @REQ-10
  Scenario: Remove the last product
    Given the cart has only "Mug"
    When the shopper removes "Mug"
    Then the shopper sees "Your cart is empty" and the total "0.00 EUR"
  @REQ-11 @REQ-12 @REQ-13
  Scenario: The total uses the current price
    Given the cart has 2 "Mug" and 1 "Pan" at 20.00 EUR
    And the price of "Mug" changes to 10.00 EUR
    When the shopper opens the cart
    Then the shopper sees the total "40.00 EUR"
  @REQ-14 @REQ-15
  Scenario Outline: Reject a quantity above the stock
    Given the cart has 4 "Mug"
    When the shopper <action>
    Then the cart has 4 "Mug" and the shopper sees "Only 5 available"
    Examples:
      | action                 |
      | adds 2 "Mug"           |
      | sets the quantity to 6 |
  @REQ-16 @REQ-17
  Scenario: The stock falls below the cart quantity
    Given the cart has 4 "Mug"
    And the stock of "Mug" falls to 0
    When the shopper opens the cart
    Then the line "Mug" has a flag, quantity 4 and available stock 0
  @REQ-11 @REQ-18
  Scenario: A product no longer exists
    Given the cart has 1 "Mug" and 1 "Pan" at 20.00 EUR
    And the data source no longer has "Mug"
    When the shopper opens the cart
    Then the line "Mug" shows "Product not available"
    And the total is "20.00 EUR"
  @REQ-19
  Scenario: The data source fails during a change
    Given the cart has 2 "Mug" and the data source gives no answer
    When the shopper sets the quantity to 3
    Then the shopper sees "Cart not changed. Try again" and the cart has 2 "Mug"
  @REQ-20
  Scenario: The data source fails when the cart opens
    Given the cart has 2 "Mug" and the data source gives no answer
    When the shopper opens the cart
    Then the shopper sees "Prices and stock are not available" and no totals
  @REQ-21
  Scenario: Two tabs change the cart
    Given two tabs opened an empty cart
    And the shopper added "Mug" in the first tab
    When the shopper adds "Pan" in the second tab
    Then the cart has "Mug" and "Pan"
```

## Business rules
| ID | Rule |
|---|---|
| BR-01 | The cart does not reserve stock (product Q4: A). |
| BR-02 | The total has no tax, shipping or discounts (product Q5: A). |
| BR-03 | All products use one currency (Q6: A). |
| BR-04 | A flagged line stays in the total at its cart quantity (product Q5: A). |
| BR-05 | The SA must confirm a source of stock data (product Q6: A). The PBI #1 requirements define no stock data. |
| BR-06 | The 5-minute data age of the PBI #1 catalog does not apply to cart prices and stock (REQ-13). |

## Quality requirements
ISO/IEC 25010:2023. Give a measurable target or `N/A: <reason>`.

| Characteristic | Target |
|---|---|
| Functional suitability | 100% of the scenarios tagged REQ-01..REQ-23 pass. |
| Performance efficiency | 95% of cart opens and changes show the result in 1 second or less (product Q2: A), at 50 requests/s with 50 cart lines. |
| Compatibility | The cart works on the 2 latest major versions of Chrome, Firefox, Safari and Edge. |
| Interaction capability | 0 errors in WCAG 2.2 level AA checks. The cart works at a screen width of 360 px and larger. |
| Reliability | 99.5% availability for each calendar month. 0 cart lines lost after a failed change. |
| Security | 0 high or critical findings in an OWASP Top 10 scan. 100% of totals use prices from the data source, not from the browser. |
| Maintainability | 80% or more line coverage from automated tests for the cart code. |
| Flexibility | The 50-line limit, 30-day period and 3-second timeout are configuration. A change needs 0 code changes. |
| Safety | N/A: The cart takes no payment and creates no order. It cannot harm people or property. |

## Open questions
### Q1. What happens when the shopper sets a quantity to 0?
Why it matters: A shopper can use 0 to mean "remove".
| Option | Result | Cost |
|---|---|---|
| A. Reject 0. The shopper uses the remove action | No removal by mistake | One more action for the shopper |
| B. Remove the cart line | Fewer actions | A typing error can remove a product |
Default used: A
Reviewer action: B (reviewer manhnd1105, PR #42)

### Q2. How many different products can one cart hold?
Why it matters: A limit bounds the browser storage and the performance test.
| Option | Result | Cost |
|---|---|---|
| A. 50 cart lines | Testable load | A large selection does not fit |
| B. 200 cart lines | Fits large selections | More work to meet the 1-second target |
Default used: A
Reviewer action: choose A or B

### Q3. How long does the browser keep an unchanged cart?
Why it matters: The product decision keeps the cart in the browser but gives no period.
| Option | Result | Cost |
|---|---|---|
| A. 30 days after the last change | Old carts go away | A late shopper loses the cart |
| B. Until the shopper clears the browser data | No expiry rule | Very old carts stay |
Default used: A
Reviewer action: choose A or B

### Q4. What happens to a cart line when the product no longer exists?
Why it matters: The system cannot get a price or stock for this line.
| Option | Result | Cost |
|---|---|---|
| A. Keep the line with a message and leave it out of the total | The shopper sees what changed | The shopper must remove the line |
| B. Remove the line and show a message | Clean cart | The shopper loses the line |
Default used: A
Reviewer action: choose A or B

### Q5. What does the cart do when the data source gives no answer?
Why it matters: The system cannot check stock or calculate a correct total.
| Option | Result | Cost |
|---|---|---|
| A. Reject adds and quantity changes, and show no totals | No wrong price or excess quantity | The shopper must try again |
| B. Use the last known price and stock | The shopper can continue | Needs stored data. Values can be wrong |
Default used: A
Reviewer action: choose A or B

### Q6. Can one cart have products in different currencies?
Why it matters: The system cannot add amounts in different currencies into one total.
| Option | Result | Cost |
|---|---|---|
| A. No. All products use one currency | One total | No support for a second currency |
| B. Yes. Show one total for each currency | Supports many currencies | More rules and more test work |
Default used: A
Reviewer action: choose A or B
