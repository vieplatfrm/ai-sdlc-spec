# Handoffs: PBI #56

Requests that a role passed to a later role. The harness writes this file. Do not edit it.

| ID | From | To | Request | Source | Status | Answer |
|---|---|---|---|---|---|---|
| H-01 | plan | adr | Payment record: table payments, UNIQUE token and order, success rows only, no new state. PBI 57 and refund PBIs read it. | TL run | done | I created ADR-11 in specs/_project/adr/ADR-11.md. It sets the table payments with UNIQUE token and UNIQUE order, success rows only, and no new payment state. (SA) |
| H-02 | plan | adr | Repeat rule: same token on a paid order replays success, other token gives already paid. Extends ADR-07 for all later write routes. | TL run | done | I updated ADR-07 in specs/_project/adr/ADR-07.md. The Decision outcome has a repeat rule table that all later write routes use. (SA) |
