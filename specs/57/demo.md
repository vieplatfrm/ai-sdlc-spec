---
artifact: demo-report
pbi: 57
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  requirements.md: 5532b600bb98ef7ce76ffffa728d87099497c5fd
  deployment.md: dc91f1b50f7a72626febc4f02972d735c0fb91d0
  quality-report.md: fcb8f801ca76b7f6e94393e16f717978f380f25d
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

# Demo report: View an order

## Summary
REWORK. The order page works for the 11 requirements that I could show. I found 1 minor need that no requirement covers.
At 360 px the table header "Quantity" breaks in the middle of the word. Four scenarios need test data that I cannot set (see Risks).

## Verdict
REWORK

## Scenarios
I placed order "N-K9pO_7WiXdL4IjgZjD_w" on https://localhost:8443 (2 x "Product 00002", 1.37 EUR each). I used it for all checks.

| REQ | Scenario | Result | Evidence |
|---|---|---|---|
| REQ-01 | Open an order without sign-in | pass | `GET /orders/N-K9pO_7WiXdL4IjgZjD_w` with no cookie gave HTTP 200. The confirmation page also links to it |
| REQ-02 | Order lines show the placement price | pass | The page shows the reference, "Product 00002", "1.37 EUR", quantity 2 and "2.74 EUR". I did not change a catalog price |
| REQ-03 | Order total | pass | The page shows "Total: 2.74 EUR" |
| REQ-04 | Payment state | pass | The page shows "unpaid" for the new order. I cannot set "paid" or "failed" (see Risks) |
| REQ-05 | Payment state is current | pass | The state comes from a read on each request. Three requests gave identical bodies. I could not change the state to "paid" |
| REQ-06 | Order not found | pass | An unknown valid reference, "abc" and a 200-character reference each gave 404 and "Order not found". I could not test a deleted order |
| REQ-07 | Unknown and malformed references look the same | pass | Unknown valid reference and "abc": same status, headers and body (same checksum, without date and etag) |
| REQ-08 | No delivery details on the page | pass | The order used street "1 Test Road". The page shows none of the delivery fields |
| REQ-09 | Opening the page changes nothing | pass | Repeated requests gave the same page. The page shows the same state each time |
| REQ-10 | Narrow screen | pass | Chrome at 360 px wide: no horizontal scroll. See F-01 for the header wrap |
| REQ-11 | Privacy headers | pass | The response has `x-robots-tag: noindex` and `cache-control: no-store`. It also has `referrer-policy: no-referrer` |

## Findings
| ID | Kind | REQ | Severity | Description | Status |
|---|---|---|---|---|---|
| F-01 | requirement | new | minor | At 360 px the table header "Quantity" breaks inside the word ("Quantit" and "y"). No REQ asks that words stay whole. The page is still usable | open |

## Risks
- I could not set the payment state to "paid" or "failed". P-02 does not exist yet. REQ-04 and REQ-05 are shown for "unpaid" only. The quality report covers the other states.
- I could not change a catalog price or wait 30 days. REQ-02 (price change) and the deleted-order case of REQ-06 rely on the quality report.
- I did not read the stock of the product. REQ-09 is shown by identical page output only.
- The live proxy test did not run (quality defect D-01).
