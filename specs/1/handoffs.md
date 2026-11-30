# Handoffs: PBI #1

Requests that a role passed to a later role. The harness writes this file. Do not edit it.

| ID | From | To | Request | Source | Status | Answer |
|---|---|---|---|---|---|---|
| H-01 | ba | sa | Choose the cache for the product list and product details, and record it with the reason in an ADR. Meet REQ-17 and BR-06 (data 5 minutes old or less). | PR #14 c7284916237 (manhnd1105) | done | I chose the cache in ADR-02: an in-process TTL cache of 60 s (LRU, 1000 keys) and Cache-Control max-age=60. The worst data age is 120 s, so REQ-17 and BR-06 (300 s or less) hold. The app does not start if the sum is more than 300 s. See solution.md, Process view and Decisions. (SA) |
