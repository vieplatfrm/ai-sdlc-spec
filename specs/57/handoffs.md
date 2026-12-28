# Handoffs: PBI #57

Requests that a role passed to a later role. The harness writes this file. Do not edit it.

| ID | From | To | Request | Source | Status | Answer |
|---|---|---|---|---|---|---|
| H-01 | plan | adr | Set the order page address /orders/<reference> and privacy policy: no-store, noindex, no-referrer, one 404 body. Affects PBI 55 and 56. | TL run | done | I wrote ADR-09: GET /orders/<reference>, with no-store, noindex and no-referrer on every status, one fixed 404 body, no reference in logs. P-01 and P-02 use this address. (SA) |
| H-02 | plan | adr | Choose one shared order read for P-02 and P-03, and the rule for an unknown payment_state. Affects PBI 56. | TL run | done | I wrote ADR-10: one readOrderByReference in src/orders/repository.js for P-02 and P-03. PAYMENT_STATES matches the ADR-06 CHECK. An unknown state gives the 503 page. (SA) |
