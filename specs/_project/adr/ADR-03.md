---
artifact: adr-madr
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  plan.md: 5c951388954f8dc425638636de9dd1e66b6c0bb5
decisions: {}
template: adr-madr
---

# ADR-03: Block outgoing connections of app and backup with an internal Compose network

## Context and problem statement
REQ-21 permits 0 connections from the `shoplite` services to hosts outside the `demo` host at run time.
REQ-08 permits outside connections only on the HTTP port and the HTTPS port of `proxy`. The defaults are 8080 and 8443 (ADR-01).
A flaw in a container can send data out (TH-20). Checkout, payment and order view (P-01 to P-03) meet this rule again.

## Decision drivers
- No order or catalog data leaves the host at run time (REQ-21, TH-20).
- Only `proxy` accepts connections from outside the host (REQ-08, D-04).
- The rule is in `compose.yaml`, so a review and a static test can see it (ADR-01).
- No host firewall change. A host change needs a person.

## Considered options
- A. Two Compose networks: `edge` (normal) for `proxy` only, and `backend` with `internal: true` for `proxy`, `app` and `backup`.
- B. One normal Compose network, and host firewall rules that drop outgoing traffic from `app` and `backup`. Rootless Podman has no root firewall chain for this, so a person must add root rules.
- C. One normal Compose network, and no block. Code review keeps outgoing calls out of the code.

## Decision outcome
Chosen option: "A", because Podman gives an `internal` network no route out of the host, and the rule is one reviewed line in `compose.yaml`.
Changed by ADR-05: `proxy` is on no Compose network. It uses the slirp4netns port handler, so it sees the real client address (D-14). It reaches `app` on a Unix socket in the volume `run`. It is the only service with published ports.
The network `edge` is removed. `backend` keeps `internal: true` for `app` and `backup`.
`app` and `backup` have no `ports` entry.
The host ports of `proxy` come from `HTTP_PORT` and `HTTPS_PORT`, with the defaults 8080 and 8443. This changes no part of the rule. The images are built before `up`, so the build still has network access for `npm ci`.

## Consequences
- Good: a code flaw or a changed package in `app` or `backup` cannot open a connection out of the host.
- Good: a static test of `compose.yaml` checks that the rule is in the file (T-05).
- Good: after T-14, the run-time test TC-66 samples `app`, `backup` and `proxy` while smoke runs, and 1 more time after it ends (REQ-21, plan Rework round 3, F-03).
- Bad: TC-66 samples TCP sockets about each 0.5 s. It can miss a very short connection or UDP traffic. The internal network stays the real block for `app` and `backup`. The test is only evidence.
- Good: no host firewall setup, so a clean host gets the same rule from the deploy command.
- Bad: a later outside call from `app` (an email or a real payment provider) needs a new ADR that changes this rule. The brief permits no provider now (D-03).
- Bad: `proxy` has a route out (on `edge` before, on its own user-mode network after ADR-05), so the rule does not block it. With a public DNS name, Caddy calls the ACME server for a certificate. With `localhost`, it makes no outside call, and TC-66 checks this.
- Bad: the `app` health check runs inside the container. A check from the host cannot reach `app` directly.
- Good: a host can move the 2 proxy ports, and `proxy` is still the only service with published ports (D-04).
- Good: REQ-08 now names the 2 proxy ports, so moved ports meet it word for word (PR #104, plan Q3: B). T-15 checks the 2 ports and port 3000 from another host.
- Architecture change: add the networks `edge` and `backend` to the Physical view (hosting line) of `project:architecture.md`.
- Architecture change: done in PR #104 and PR #112. The hosting line says "1 HTTP port and 1 HTTPS port", with the defaults 8080 and 8443.
- Good: the rule works the same on rootless Podman 4.9. A test on the `demo` host found no route out for `app` (ADR-01). T-19 moves TC-66 to Podman.
- Bad: rootless Podman cannot publish a port below 1024. A public name with a trusted certificate needs a root port forward from 80 and 443. That forward must not reach `app`.
- Bad: option B needs root changes on the host that are outside Compose, and the MVP has no root right (ADR-01). Option C does not meet REQ-21 when a dependency changes.
- Bad: on a rootless bridge, `rootlessport` hides the client address, so the first design shared 1 rate limit for all clients (D-14). ADR-05 moves `proxy` out of `edge` and `backend` to fix it. The rule for `app` and `backup` does not change (REQ-21).
- Architecture change: ADR-05 replaces `edge` in the Physical view with the user-mode network of `proxy`.
