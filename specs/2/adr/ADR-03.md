---
artifact: adr-madr
pbi: 2
status: approved
harness_version: 1.10.1
template_version: 1.1.0
upstream:
  requirements.md: 13961b002b09084c6e454b9a159accf07d044786
decisions: {}
template: adr-madr
---

# ADR-03: Server HTML with a small script that updates the cart without a reload

## Context and problem statement
The cart must show the new lines and total after each change, without a page reload by the shopper (REQ-22). The cart must feel fast (p95 1 s).
The PBI #1 pages use server HTML and no client JavaScript (PBI #1 ADR-03). WCAG 2.2 AA and 4 browsers are targets.

## Decision drivers
- REQ-22: no page reload by the shopper.
- One place for the cart rules and the rendering, on the server.
- WCAG 2.2 AA: the shopper must hear the message after a change.
- Reuse the `html` tag, the views and the styles of PBI #1.

## Considered options
- A. Server-rendered HTML forms. A small script `public/cart.js` sends each form with `fetch` and the stored cart lines (ADR-01). The server answers with the cart `<main>`, and the script puts it in the page.
- B. HTML forms only. The browser loads the new page after each POST. It cannot read `localStorage` (ADR-01).
- C. A JSON cart API and a client-rendered cart page.

## Decision outcome
Chosen option: "A", because the shopper does not reload, and the server keeps all rules and HTML. With the cart in `localStorage` (ADR-01), the cart needs the script. A `<noscript>` message tells the shopper.
- The script parses the answer with `DOMParser` and uses `replaceChildren`. It never writes a response string with `innerHTML`.
- The message element has `role="status"`, so a screen reader reads it after the swap.
- Status codes: 400 invalid quantity (REQ-08), 409 cart full or stock (REQ-06, REQ-14), 503 data source timeout (REQ-19, REQ-20).

## Consequences
- Good: One rendering path on the server. The tests use supertest for the rules and Playwright for REQ-22.
- Good: No build step and no framework.
- Bad: The app has client JavaScript for the first time. It needs a CSP and a browser test.
