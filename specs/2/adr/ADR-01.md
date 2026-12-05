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

# ADR-01: Keep the cart in a first-party cookie that the server reads

## Context and problem statement
The browser of the shopper keeps the cart, with no sign-in (product Q1: A, REQ-04). The cart must stay after a browser restart and go away 30 days after the last change (REQ-05).
Changes from all tabs must apply to the latest stored cart (REQ-21). Totals must use prices from the data source, not from the browser (Security target).

## Decision drivers
- No sign-in and no cart on the server side (product Q1: A).
- The server checks every change against the current stock (REQ-14, REQ-16).
- The PBI #1 pages work with no client JavaScript (PBI #1 ADR-03).
- 50 cart lines or fewer (REQ-06) must fit in the store.

## Considered options
- A. One cookie `__Host-cart` with only product IDs, quantities and the time of the last change. The server reads it on each request and writes it after each change.
- B. Browser `localStorage`. Client JavaScript sends the lines to the server for each check and total.
- C. A cart table on the server. An anonymous random cart ID in a cookie points to it.

## Decision outcome
Chosen option: "A", because the server gets the latest cart with every request without client code. It meets REQ-04, REQ-05 and REQ-21 with the browser as the store.
- Format: `v1.<lastChangeEpochS>.<id>x<qty>-<id>x<qty>...`. 50 lines use about 700 bytes, below the 4096-byte cookie limit.
- Attributes: `Secure`, `HttpOnly`, `SameSite=Lax`, `Path=/`, `Max-Age` = `CART_TTL_DAYS` in seconds. Each change writes the cookie again, so the period starts again (REQ-05).
- The server also treats a cookie with a last-change time older than `CART_TTL_DAYS` as an empty cart. This makes REQ-05 testable.
- The cookie has no prices and no names. The server reads them from the data source (ADR-02).

## Consequences
- Good: No new data store, no purge job and no personal data on the server.
- Good: Every tab sends the same cookie, so each change starts from the latest stored cart (REQ-21).
- Bad: Two changes from two tabs in the same few milliseconds can race. The last response wins and one change is lost. A person cannot click two tabs this fast in practice.
- Bad: The shopper can edit the cookie. The server must check it fully on each request (TH-01).
- Bad: Option C stays the path to a cart on many devices, if a later PBI adds sign-in.
