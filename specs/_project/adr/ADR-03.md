---
artifact: adr-madr
pbi: 62
status: approved
harness_version: 1.19.1
template_version: 1.1.0
upstream:
  plan.md: f883c4b2838ee32ae07e5f65e5792fee7333d869
decisions: {}
template: adr-madr
---

# ADR-03: Block outgoing connections of app and backup with an internal Compose network

## Context and problem statement
REQ-21 permits 0 connections from the `shoplite` services to hosts outside the `demo` host at run time.
REQ-08 permits outside connections only on ports 80 and 443 of `proxy`.
A flaw in a container can send data out (TH-20). Checkout, payment and order view (P-01 to P-03) meet this rule again.

## Decision drivers
- No order or catalog data leaves the host at run time (REQ-21, TH-20).
- Only `proxy` accepts connections from outside the host (REQ-08, D-04).
- The rule is in `compose.yaml`, so a review and a static test can see it (ADR-01).
- No host firewall change. A host change needs a person.

## Considered options
- A. Two Compose networks: `edge` (normal) for `proxy` only, and `backend` with `internal: true` for `proxy`, `app` and `backup`.
- B. One normal Compose network, and host firewall rules (`iptables` `DOCKER-USER` chain) that drop outgoing traffic from `app` and `backup`.
- C. One normal Compose network, and no block. Code review keeps outgoing calls out of the code.

## Decision outcome
Chosen option: "A", because Docker gives an `internal` network no route out of the host, and the rule is one reviewed line in `compose.yaml`.
`proxy` is on both networks. It is the only service that can reach `app`, and the only service with published ports.
`app` and `backup` have no `ports` entry. The images are built before `up`, so the build still has network access for `npm ci`.

## Consequences
- Good: a code flaw or a changed package in `app` or `backup` cannot open a connection out of the host.
- Good: a static test of `compose.yaml` proves the rule (T-05). An end-to-end test records 0 outgoing connections (T-08).
- Good: no host firewall setup, so a clean host gets the same rule from the deploy command.
- Bad: a later outside call from `app` (an email or a real payment provider) needs a new ADR that changes this rule. The brief permits no provider now (D-03).
- Bad: `proxy` is on `edge`, so the rule does not block it. With a public DNS name, Caddy calls the ACME server for a certificate. With `localhost`, it makes no outside call.
- Bad: the `app` health check runs inside the container. A check from the host cannot reach `app` directly.
- Architecture change: add the networks `edge` and `backend` to the Physical view (hosting line) of `project:architecture.md`.
- Bad: option B needs root changes on the host that are outside Compose. Option C does not meet REQ-21 when a dependency changes.
