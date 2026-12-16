# Handoffs: PBI #62

Requests that a role passed to a later role. The harness writes this file. Do not edit it.

| ID | From | To | Request | Source | Status | Answer |
|---|---|---|---|---|---|---|
| H-01 | plan | adr | Block run-time network access out of the host for app and backup with an internal Compose network (PBI 62 H-01). P-01 to P-03 meet it again. | TL run | done | I created ADR-03: app and backup only on the internal Compose network backend. Only proxy is on edge and publishes ports (REQ-08, REQ-21). (SA) |
| H-02 | plan | adr | Choose the app base image: node:22-bookworm-slim or node:22-alpine (PBI 62 H-02). Native modules like better-sqlite3 and later PBIs depend on it. | TL run | done | I created ADR-04: node:22-bookworm-slim, pinned to a patch version, build and run stages, USER node. Alpine is rejected because of musl and native modules. (SA) |
| H-03 | plan | adr | Choose how proxy gets the real client address on rootless Podman 4.9 and still reaches app on internal backend (D-14, TH-04). Can change ADR-03. Later PBIs meet it again. | TL run | done | I created ADR-05: proxy uses network_mode slirp4netns:port_handler=slirp4netns, which keeps the client address (D-14). proxy reaches app on a Unix socket in volume run. I updated ADR-03: edge is removed, app and backup stay on internal backend (REQ-21). Fallback: pasta. (SA) (SA) |
