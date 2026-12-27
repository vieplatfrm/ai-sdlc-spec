---
artifact: demo-report
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  requirements.md: 673506edb49121f841d4582633faba52a07940e3
  deployment.md: 4374be384b0ab8c53393aef450559fa352993b0e
  quality-report.md: d16e104398cda6f54636254faa7975372e09de83
decisions: {}
template: demo-report
open_findings: 0
section_lines:
  Scenarios: 40
  Findings: 30
no_na:
  - Summary
  - Verdict
  - Scenarios
---

# Demo report: Checkout and place order

## Summary
I checked the deployed app (https://localhost:8443, version 4b61997) against 17 REQ. 15 REQ pass on the app. 2 REQ have no demo evidence.
The earlier finding F-01 (REQ-12) is fixed: the page now sends `seenTotal`. I found 0 open findings.
Verdict: ACCEPTED.

## Verdict
ACCEPTED

## Scenarios
I used the page routes of the app (`/checkout/view`, `/checkout/orders`) with the same JSON as the checkout page script. I used product 4 (price 2.11 EUR, stock 22 at the start) for the order tests.

| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Review the cart at checkout | pass | Cart of 2 × Product 00002: the review shows the name, "1.37 EUR", quantity 2, line total "2.74 EUR" and "Total: 2.74 EUR" |
| REQ-02 | Empty cart | pass | The review shows "Your cart is empty". A direct place with 0 lines gives HTTP 409 and "Your cart is empty" |
| REQ-03 | Notice for made-up data | pass | The page `/checkout` shows "Enter made-up data only. ShopLite deletes orders after 30 days." before the form |
| REQ-04 | Delivery form fields | pass | The form has full name, street, city, postal code and country. The form starts hidden until the review allows an order |
| REQ-05 | Reject an invalid delivery field | pass | Empty full name, 3 spaces in city, 101 characters in street and empty country each gave HTTP 400 with an error for that field only. The answer returned the typed values. No order was created |
| REQ-06 | Place a valid order | pass | 2 × Product 00004 gave an order with a reference and "Total: 4.22 EUR" (2 × 2.11 EUR) |
| REQ-07 | Order reference is random | pass | References have 22 base64url characters (128 bits), for example "xRL4jt2bRhPqxV7kk9CcTQ". Two orders gave different references. I did not check the generator source |
| REQ-08 | Stock goes down with the order | pass | After an order of 2, an oversize order showed "Only 20 available" (start: 22). After an order of 1, it showed "Only 19 available" |
| REQ-09 | Quantity above stock at placement | pass | An order of 100000 gave HTTP 409 and "Only 20 available". Stock stayed unchanged |
| REQ-10 | Two shoppers buy the last item | pass | Two orders of 17 sent at the same time (stock 19): one got "Order placed", the other got HTTP 409 and "Only 2 available". Stock was never below 0 |
| REQ-11 | Product no longer exists | pass | Product 99999999 gave HTTP 409 and "Product not available" |
| REQ-12 | Price changed after review | pass | The page script now sends `seenTotal` with the order (F-01 fixed). A request with a wrong `seenTotal` (100) gave HTTP 409, "Prices changed. Review your cart" and the current total "2.11 EUR". No order was created. I could not change a real price on the demo host |
| REQ-13 | Repeated submit | pass | The same token sent 2 times gave the same order reference and one "Total: 4.22 EUR". Stock went down once, not twice |
| REQ-14 | Confirmation after the order | pass | The answer shows "Order placed", the reference and the total. The page script clears the cart after the confirmation |
| REQ-15 | Error while placing the order | not run | I cannot make the data store fail on the demo host. The quality report shows a rollback test and a browser scenario that pass |
| REQ-16 | Delete old orders | not run | I cannot age an order by 29, 30 or 31 days on the demo host. The quality report shows tests for all 3 ages that pass |
| REQ-17 | Checkout on a small screen without sign-in | pass | All checkout calls worked with no sign-in. The pages have a viewport tag and the style sheet uses a fluid layout. I did not measure scroll width in a browser |

## Findings
| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| N/A | N/A | N/A | N/A | No open finding. F-01 from the earlier demo (REQ-12, `seenTotal` not sent) is fixed and is no longer open | N/A |

## Risks
- REQ-15 and REQ-16 have no demo evidence. They depend on the automated tests of the quality report.
- REQ-12 and REQ-17 were checked by request and by page script, not by a person in a browser.
- The rate limit on `/checkout` is checked by config review only (TC-56 did not run).
- My tests used stock of product 4 on the demo host. Stock of this product is now 2. Unpaid orders keep stock until the 30-day cleanup (Q1 and Q3 of the requirements).
- The cleanup interval cannot be set on the host (deployment Q1, default A).
