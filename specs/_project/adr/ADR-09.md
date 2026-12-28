---
artifact: adr-madr
pbi: 57
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  plan.md: 975bbada11c5088eb24ddbfbbc811a4e4124446e
decisions: {}
template: adr-madr
---

# ADR-09: Serve the order page at /orders/<reference> with no-store, noindex, no-referrer and one 404 body

## Context and problem statement
A guest shopper opens an order with its reference only, with no sign-in (REQ-01, BR-01, requirements Q3: A).
The confirmation page of P-01 (PBI 55) links to the address, and P-02 (PBI 56) can return to it. A change of the address later breaks saved links.
The reference is a secret in a URL. Caches, search engines and referrers must not keep it (REQ-05, REQ-11, architecture TH-06).
An unknown reference and a malformed reference must look the same (REQ-06, REQ-07).

## Decision drivers
- One stable address that P-01, P-02 and P-03 use.
- The reference leaks to no cache, search index, referrer or app log (architecture TH-06, TH-11).
- A person cannot tell an unknown, malformed or deleted reference apart (REQ-07, architecture TH-05).
- No new component, service or configuration (ADR-02).

## Considered options
- A. `GET /orders/<reference>`. Every response of the route (200, 404, 405 and 503) has `Cache-Control: no-store`, `X-Robots-Tag: noindex` and `Referrer-Policy: no-referrer`. One fixed 404 body "Order not found" for every not-found case.
- B. `GET /orders?ref=<reference>`, with the same headers and the same 404 body.
- C. A form that sends the reference with `POST /orders/lookup`. The reference is never in the URL.
- D. As A, but the headers only on the 200 response, and a 404 body that repeats the reference.

## Decision outcome
Chosen option: "A", because it is one direct link from the confirmation page, and the headers cover every response of the route.
Rules for all PBIs:
- The path is `/orders/<reference>`. The reference is the 22-character base64url value of P-01 (ADR-06). Nothing else identifies an order in a URL.
- The headers above are set by the order router, on every status, before any other handler runs. The proxy does not remove them.
- The 404 body is one constant. It does not contain the reference. Unknown, malformed and deleted references take one code path (plan Behaviour step 2 and step 4).
- The app never logs the reference or a URL path under `/orders/`.
- Only `GET` is permitted on the route. Other methods give 405 with the same headers (architecture TH-14).
- P-02 redirects to this address after a payment. It does not add a second order address.

## Consequences
- Good: P-01 and P-02 link to one known address. The confirmation page needs no form.
- Good: one fixed body and one code path remove the difference that TH-04 of the plan describes.
- Good: `no-store` gives REQ-05 (no cached value) with no extra work.
- Bad: the reference is in the URL, so browser history and the proxy access log keep it. The proxy log format must leave out the path, or a person accepts this on the demo host.
- Bad: option B has the same leak and a less clean link. Option C needs one more page and one more error case, and the confirmation page cannot link directly. Option D leaks the reference through a cached or indexed 404 page.
- Architecture change: none. This ADR gives the exact rule for SC-04 and TH-06. It adds `X-Robots-Tag: noindex` to the TH-06 control of the architecture.
