# Handoffs: PBI #62

Requests that a role passed to a later role. The harness writes this file. Do not edit it.

| ID | From | To | Request | Source | Status | Answer |
|---|---|---|---|---|---|---|
| H-01 | plan | adr | Block run-time network access out of the host for app and backup with an internal Compose network (PBI 62 H-01). P-01 to P-03 meet it again. | TL run | open |  |
| H-02 | plan | adr | Choose the app base image: node:22-bookworm-slim or node:22-alpine (PBI 62 H-02). Native modules like better-sqlite3 and later PBIs depend on it. | TL run | open |  |
