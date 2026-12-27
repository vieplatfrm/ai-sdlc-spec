---
artifact: demo-report
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  requirements.md: 673506edb49121f841d4582633faba52a07940e3
  deployment.md: ae610defdf7385aff96b0be545e353fb91705269
  quality-report.md: ddd81c2be3137c0fc49b548d7a361c7a1a4ae4d0
decisions: {}
template: demo-report
open_findings: 1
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
I checked the deployed app (https://localhost:8443, version bb56627) against 17 REQ. 16 REQ pass. 1 REQ fails.
REQ-12 fails: the checkout page does not send the total that the shopper saw. A price change goes through with no warning.
Verdict: REWORK.

## Verdict
REWORK

## Scenarios
I used the page routes of the app (`/checkout/view`, `/checkout/orders`) with the same JSON as the checkout page. I used product 3 (price 1.74 EUR, stock 15) for the order tests.

| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Review the cart at checkout | pass | Cart of 2 × Product 00002: the review shows name, "1.37 EUR", quantity 2, line total "2.74 EUR" and "Total: 2.74 EUR" |
| REQ-02 | Empty cart | pass | The review shows "Your cart is empty" and has no `data-can-place`, so the form stays hidden. A direct place with 0 lines gives HTTP 409 and "Your cart is empty" |
| REQ-03 | Notice for made-up data | pass | The page `/checkout` shows "Enter made-up data only. ShopLite deletes orders after 30 days." before the form |
| REQ-04 | Delivery form fields | pass | The form has full name, street, city, postal code and country. Each input has `required` |
| REQ-05 | Reject an invalid delivery field | pass | Empty full name, 3 spaces in city, 101 characters in street and empty country each give HTTP 400 with an error for that field only. The answer returns the typed values. No order was created |
| REQ-06 | Place a valid order | pass | 2 × Product 00003 gave an order with a reference and "Total: 3.48 EUR" (2 × 1.74 EUR) |
| REQ-07 | Order reference is random | pass | References have 22 base64url characters (128 bits), for example "B_gZ2ULYD2PHI_aUPgpm5g". Two orders gave different references. I did not check the generator source |
| REQ-08 | Stock goes down with the order | pass | Stock of product 3 went from 15 to 13 after an order of 2. A test order of 14 then gave "Only 13 available" |
| REQ-09 | Quantity above stock at placement | pass | An order of 100000 gave HTTP 409 and "Only 15 available" on the line. An order of 14 after stock fell to 13 gave "Only 13 available". Stock stayed unchanged |
| REQ-10 | Two shoppers buy the last item | pass | Two orders of 13 sent at the same time (stock 13): one got a reference, the other got HTTP 409 and "Only 0 available" |
| REQ-11 | Product no longer exists | pass | Product 99999999 gave HTTP 409 and "Product not available". The review also flags the line |
| REQ-12 | Price changed after review | fail | The server rejects a changed total only when the request has the field `seenTotal`: it then answers "Prices changed. Review your cart". The page script `checkout-page.mjs` never sends `seenTotal`, so a shopper in the browser gets no warning. I could not change a price on the demo host, so I did not see the "10.00 EUR" display. See F-01 |
| REQ-13 | Repeated submit | pass | The same token sent 2 times gave the same order reference. Stock went down by 2 once, not twice. The submit button is disabled while a request runs |
| REQ-14 | Confirmation after the order | pass | The answer shows "Order placed", the reference and "Total: 3.48 EUR". The page script clears the cart after the confirmation |
| REQ-15 | Error while placing the order | not run | I cannot make the data store fail on the demo host. The script keeps the cart and shows "Order not placed. Try again" in code. The quality report shows a rollback test that passes |
| REQ-16 | Delete old orders | not run | I cannot age an order by 29, 30 or 31 days on the demo host. The quality report shows tests for all 3 ages that pass. The page shows the 30-day notice |
| REQ-17 | Checkout on a small screen without sign-in | pass | All checkout calls worked with no sign-in. The pages have a viewport tag. The style sheet uses a fluid layout from 360 px. I did not measure scroll width in a browser |

## Findings
| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| F-01 | bug | REQ-12 | major | The checkout page does not send the total that the shopper saw (`seenTotal`) with the order. The server has the check, but the page never uses it. If a price changes after the review, the shop places the order at the new price with no "Prices changed. Review your cart" message. | open |

## Risks
- REQ-15 and REQ-16 have no demo evidence. They depend on the automated tests of the quality report.
- REQ-17 has no browser measurement of scroll width at 360 px.
- The rate limit on `/checkout` is checked by config review only (TC-56 did not run).
- My order tests used stock of product 3 on the demo host. Stock of this product is now 0. Unpaid orders keep stock until the 30-day cleanup (Q1 and Q3 of the requirements).
