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

# ADR-01: Keep the cart in browser localStorage and send the lines with each request

## Context and problem statement
The browser of the shopper keeps the cart, with no sign-in (product Q1: A, REQ-04). The cart must stay after a browser restart and go away 30 days after the last change (REQ-05).
Changes from all tabs must apply to the latest stored cart (REQ-21). Totals must use prices from the data source, not from the browser (Security target).

## Decision drivers
- No sign-in and no cart on the server side (product Q1: A).
- The server checks every change against the current stock (REQ-14, REQ-16).
- The reviewer chose option B for solution Q1 on PR #44.
- 50 cart lines or fewer (REQ-06) must fit in the store.

## Considered options
- A. One cookie `__Host-cart` with only product IDs, quantities and the time of the last change. The server reads it on each request and writes it after each change.
- B. Browser `localStorage`. Client JavaScript sends the lines to the server for each check and total.
- C. A cart table on the server. An anonymous random cart ID in a cookie points to it.

## Decision outcome
Chosen option: "B", because the reviewer chose it (solution Q1: B). It meets REQ-04 and REQ-21 with the browser as the store and keeps no cart data on the server.
- Key `shoplite.cart`. Value: JSON `{"v":1,"changed":<epoch s>,"lines":[[id,qty],...]}`. 50 lines use about 800 bytes.
- `cart.js` sends this value in the JSON body of each cart request. The server checks it fully (TH-01) and never trusts it for prices (TH-02).
- A success answer holds the new cart in `data-cart` on `<main>`, with `changed` set by the server. `cart.js` writes only this value to the store.
- REQ-05: `cart.js` clears a cart with `changed` older than `CART_TTL_DAYS`. The server also treats such a cart as empty. This makes REQ-05 testable.
- The store has no prices and no names. The server reads them from the data source (ADR-02).

## Consequences
- Good: No new data store, no purge job, no cookie and no personal data on the server. No CSRF risk, because requests carry no credential.
- Good: All tabs share one store. `cart.js` reads it just before each request, and a `storage` event updates the other tabs (REQ-21).
- Bad: The cart needs JavaScript. Without it, the cart page shows a `<noscript>` message and the add form does not work.
- Bad: Every script on the site can read the store, because `localStorage` has no `HttpOnly` (TH-03).
- Bad: Safari deletes script-written storage after 7 days with no visit, so REQ-05 holds only for 7 days there (Q4).
- Bad: Two changes from two tabs in the same few milliseconds can race. The last answer wins and one change is lost.
- Bad: Option C stays the path to a cart on many devices, if a later PBI adds sign-in.
