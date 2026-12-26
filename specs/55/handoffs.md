# Handoffs: PBI #55

Requests that a role passed to a later role. The harness writes this file. Do not edit it.

| ID | From | To | Request | Source | Status | Answer |
|---|---|---|---|---|---|---|
| H-01 | plan | adr | Order data model: orders and order_lines tables, integer minor units, epoch time, payment_state text. P-02 and P-03 (PBI 56, 57) build on it. | TL run | done | I created ADR-06 in specs/_project/adr/. It chooses the tables orders and order_lines, integer minor units, epoch seconds and payment_state TEXT with a CHECK. P-02 and P-03 build on it. (SA) |
| H-02 | plan | adr | Checkout idempotency: client-made token with a unique index, or a server-issued token. P-02 payment must use the same pattern. | TL run | done | I created ADR-07 in specs/_project/adr/. It chooses a client-made 128-bit token with a UNIQUE index, checked in one immediate transaction. P-02 payment uses the same pattern. (SA) |
| H-03 | plan | adr | Order cleanup: in-process timer at start and hourly in app, or an external job. Affects a second host and the backup job. | TL run | done | I created ADR-08 in specs/_project/adr/. It chooses the in-process cleanup in app at start and each hour. It records the effect of a second host and of the backup job. (SA) |
