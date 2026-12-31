# Handoffs: PBI #56

Requests that a role passed to a later role. The harness writes this file. Do not edit it.

| ID | From | To | Request | Source | Status | Answer |
|---|---|---|---|---|---|---|
| H-01 | plan | adr | Payment record: table payments, UNIQUE token and order, success rows only, no new state. PBI 57 and refund PBIs read it. | TL run | open |  |
| H-02 | plan | adr | Repeat rule: same token on a paid order replays success, other token gives already paid. Extends ADR-07 for all later write routes. | TL run | open |  |
