---
artifact: requirements
pbi: 1
status: approved
harness_version: 1.4.1
template_version: 1.1.0
upstream:
  product.md: cf9560e695765fb8e30bcab9863d10f13144331e
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: 'B (reviewer manhnd1105, PR #14)'
  Q4: A (default)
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
# Requirements: Product catalog

## Summary
The system shows shoppers a read-only list of products in pages of 20 products (product Q3: A).
A shopper can open one product and see its name, price, description, categories and one image (product Q1: A).
A shopper can filter the list by one category. A product can have many categories (product Q2: B).

## Context
There is one actor (shopper) and one system. There are no external systems in scope.
The diagram shows the user flow of the shopper through the pages (US-01 to US-03) and the messages for each error case.

![User flow](diagrams/ba-user-flow.svg)

## Requirements
One statement per requirement. Use "shall". Use measurable values.

| ID | Requirement | Story |
|---|---|---|
| REQ-01 | The system shall show the product list in pages of 20 products or fewer. | US-01 |
| REQ-02 | The system shall show the name, price and one image for each product in the product list. | US-01 |
| REQ-03 | The system shall sort the product list by product name, A to Z, so that each product is on exactly one page. | US-01 |
| REQ-04 | The system shall show the page number and the total number of pages, with controls to go to the previous page and the next page. | US-01 |
| REQ-05 | The system shall show the message "Page not found" when the shopper asks for a page number larger than the total number of pages (Q3: B). | US-01 |
| REQ-06 | The system shall show the message "No products yet" when the catalog has 0 products. | US-01 |
| REQ-07 | The system shall show the name, price, description, all categories and one image of a product on the product details page. | US-02 |
| REQ-08 | The system shall show a placeholder image when a product has no image. | US-01, US-02 |
| REQ-09 | The system shall show the message "Product not found" when the shopper opens a product that does not exist. | US-02 |
| REQ-10 | The system shall show the list of all categories that have 1 or more products, so that the shopper can choose one category. | US-03 |
| REQ-11 | The system shall show only the products that have the chosen category when the shopper filters by one category. | US-03 |
| REQ-12 | The system shall show a product in the filtered list when the chosen category is one of its many categories. | US-03 |
| REQ-13 | The system shall apply the page size of REQ-01 and the sort order of REQ-03 to the filtered list. | US-03 |
| REQ-14 | The system shall show the full product list again, starting at page 1, when the shopper clears the filter. | US-03 |
| REQ-15 | The system shall show an empty list with the message "No products in this category" when the chosen category does not exist or has 0 products. | US-03 |
| REQ-16 | The system shall show each price with its currency and 2 decimal places. | US-01, US-02 |
| REQ-17 | The system shall show a change to product data in the product list, the filtered list and the product details page 5 minutes or less after the change (Q4: A). | US-01, US-02, US-03 |

## Scenarios
Each scenario has the tag of the requirement it proves.

```gherkin
Feature: Product catalog

  @REQ-01 @REQ-04
  Scenario Outline: The product list is in pages of 20 products
    Given the catalog has <total> products
    When the shopper opens page <page> of the product list
    Then the shopper sees <shown> products
    And the shopper sees "Page <page> of <pages>"

    Examples:
      | total | page | shown | pages |
      | 5     | 1    | 5     | 1     |
      | 20    | 1    | 20    | 1     |
      | 45    | 1    | 20    | 3     |
      | 45    | 3    | 5     | 3     |

  @REQ-02 @REQ-16
  Scenario: Each product in the list shows its name, price and image
    Given the catalog has the product "Blue mug" with the price 9.5 EUR and an image
    When the shopper opens the product list
    Then the shopper sees "Blue mug", "9.50 EUR" and the image of "Blue mug"

  @REQ-03
  Scenario: The product list is sorted by name
    Given the catalog has the products "Cup", "Apron" and "Bowl"
    When the shopper opens the product list
    Then the shopper sees the products in the order "Apron", "Bowl", "Cup"

  @REQ-04
  Scenario: The shopper goes to the next page
    Given the catalog has 45 products
    And the shopper sees page 1 of the product list
    When the shopper goes to the next page
    Then the shopper sees products 21 to 40 in the sort order

  @REQ-05
  Scenario: The shopper asks for a page that does not exist
    Given the catalog has 45 products
    When the shopper opens page 9 of the product list
    Then the shopper sees the message "Page not found"

  @REQ-06
  Scenario: The catalog is empty
    Given the catalog has 0 products
    When the shopper opens the product list
    Then the shopper sees the message "No products yet"

  @REQ-07 @REQ-16
  Scenario: The shopper opens one product
    Given the product "Blue mug" has a price, a description, an image and the categories "Kitchen" and "Gifts"
    When the shopper opens the product "Blue mug"
    Then the shopper sees the name, the price, the description and the image of "Blue mug"
    And the shopper sees the categories "Kitchen" and "Gifts"

  @REQ-08
  Scenario Outline: A product without an image shows a placeholder
    Given the product "Plain cup" has no image
    When the shopper opens the <view>
    Then the shopper sees the placeholder image for "Plain cup"

    Examples:
      | view                          |
      | product list                  |
      | product details of "Plain cup" |

  @REQ-09
  Scenario: The shopper opens a product that does not exist
    Given the catalog has no product with the ID "999"
    When the shopper opens the product with the ID "999"
    Then the shopper sees the message "Product not found"

  @REQ-10
  Scenario: The shopper sees the categories that have products
    Given the category "Kitchen" has 3 products
    And the category "Garden" has 0 products
    When the shopper opens the product list
    Then the shopper can choose the category "Kitchen"
    And the shopper cannot choose the category "Garden"

  @REQ-11
  Scenario: The shopper filters by one category
    Given the products "Blue mug" and "Pan" have the category "Kitchen"
    And the product "Rake" has the category "Garden"
    When the shopper filters the list by "Kitchen"
    Then the shopper sees "Blue mug" and "Pan"
    And the shopper does not see "Rake"

  @REQ-12
  Scenario Outline: A product with many categories shows in each of its categories
    Given the product "Blue mug" has the categories "Kitchen" and "Gifts"
    When the shopper filters the list by "<category>"
    Then the shopper sees "Blue mug"

    Examples:
      | category |
      | Kitchen  |
      | Gifts    |

  @REQ-13
  Scenario: The filtered list is in pages of 20 products
    Given the category "Kitchen" has 25 products
    When the shopper filters the list by "Kitchen"
    Then the shopper sees the first 20 "Kitchen" products in the sort order
    And the shopper sees "Page 1 of 2"

  @REQ-14
  Scenario: The shopper clears the filter
    Given the shopper filters the list by "Kitchen"
    When the shopper clears the filter
    Then the shopper sees page 1 of the full product list

  @REQ-15
  Scenario: The shopper filters by a category that does not exist
    Given the catalog has no category "Toys"
    When the shopper filters the list by "Toys"
    Then the shopper sees an empty list
    And the shopper sees the message "No products in this category"

  @REQ-17
  Scenario Outline: The shopper sees changed product data after 5 minutes or less
    Given the product "Blue mug" has the category "Kitchen" and the price 9.50 EUR
    And the price of "Blue mug" changes to 12.00 EUR
    When the shopper opens the <view> 5 minutes after the change
    Then the shopper sees the price "12.00 EUR" for "Blue mug"

    Examples:
      | view                          |
      | product list                  |
      | product list filtered by "Kitchen" |
      | product details of "Blue mug" |
```

## Business rules
| ID | Rule |
|---|---|
| BR-01 | A product has 1 or more categories (product Q2: B). |
| BR-02 | A filter uses exactly 1 category at a time. |
| BR-03 | The catalog is read-only for shoppers. Shoppers cannot add, change or delete products. |
| BR-04 | A shopper does not need to log in to see the catalog. |
| BR-05 | Each product has exactly 1 price in 1 currency (see Q2). |
| BR-06 | Product data that the shopper sees can be up to 5 minutes old (Q4: A). Real-time stock and price changes are out of scope (product.md). |

## Quality requirements
ISO/IEC 25010:2023. Give a measurable target or `N/A: <reason>`.

| Characteristic | Target |
|---|---|
| Functional suitability | 100% of the scenarios tagged REQ-01..REQ-17 pass. |
| Performance efficiency | p95 server response 500 ms or less for a list page, a filtered page and a details page, at 50 requests/s with 10,000 products. |
| Compatibility | The pages work on the 2 latest major versions of Chrome, Firefox, Safari and Edge. |
| Interaction capability | The pages pass WCAG 2.2 level AA checks with 0 errors. The pages work at a screen width of 360 px and larger. |
| Reliability | 99.5% availability for each calendar month. |
| Security | 0 high or critical findings in an OWASP Top 10 scan. The catalog endpoints accept only read requests (HTTP GET). |
| Maintainability | 80% or more line coverage from automated tests for the catalog code. |
| Flexibility | The page size is configuration. A change to the page size needs 0 code changes. |
| Safety | N/A: The catalog is read-only and shows public product data. It cannot cause harm to people or property. |

## Open questions
### Q1. In which order does the product list show the products?
Why it matters: Sort is out of scope, but pages need a fixed order so that each product is on exactly one page.

| Option | Result | Cost |
|---|---|---|
| A. By product name, A to Z | Easy to scan | Low |
| B. Newest product first | Shows new products first | Needs a "date added" field |

Default used: A
Reviewer action: choose A or B

### Q2. How does the system show the price?
Why it matters: The PBI does not say if there is one currency or many.

| Option | Result | Cost |
|---|---|---|
| A. One currency for each product, 2 decimal places, currency code after the amount | Simple and clear | Low |
| B. Price in the currency of the shopper | Better for shoppers in many countries | Needs exchange rates. Out of scope for version 1 |

Default used: A
Reviewer action: choose A or B

### Q3. What happens when the shopper asks for a page number that does not exist?
Why it matters: A link or a bookmark can point to a page that no longer exists.

| Option | Result | Cost |
|---|---|---|
| A. Show the last page | No dead end | Low |
| B. Show the message "Page not found" | Clear for the shopper | The shopper must go back |

Default used: B (reviewer choice in PR #14)
Reviewer action: none. The reviewer chose B in PR #14.

### Q4. How old can the product data be when the shopper sees it?
Why it matters: A cache makes pages faster, but the shopper can see old prices. Real-time changes are out of scope.
The SA chooses the cache product. This answer sets the maximum age that the cache can have.

| Option | Result | Cost |
|---|---|---|
| A. 5 minutes or less | Good cache use. Price changes show quickly | Low |
| B. 60 seconds or less | Shoppers see changes almost at once | More load on the database |
| C. 1 hour or less | Best cache use and lowest load | Shoppers can see an old price for up to 1 hour |

Default used: A
Reviewer action: choose A, B or C
