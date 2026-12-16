---
artifact: adr-madr
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  plan.md: e4ff5b285bc008a64d9ea2152b5e7caad322e442
decisions: {}
template: adr-madr
---

# ADR-01: Run ShopLite with rootless Podman and Compose on one host

## Context and problem statement
The code repo has a proxy Dockerfile but no deploy method, restart policy or backup.
The brief asks for 99.0% monthly availability on one host with no paid services (G-03, Quality targets).

## Decision drivers
- One command deploys the merged code, and one command proves that it runs.
- The same result on each run, with no paid service.
- A client must not reach the app port directly.

## Considered options
- A. Rootless Podman with `podman compose` on one existing Linux host, with images built on that host.
- A2. Docker Engine with Compose on the same host. This was the first choice. It was replaced on 2026-12-16.
- B. Node.js and Caddy as systemd services on the host.
- C. A free tier of a managed platform.
- D. Kubernetes on one node.

## Decision outcome
Chosen option: "A", because it declares the services, volumes, restart policy and network in one file.
It needs no root daemon and it reuses the same `compose.yaml`. The default proxy ports are 8080 and 8443, so ShopLite does not compete for 80 and 443.
Podman alone does not remove a port conflict. The unprivileged default ports do.
The Compose network keeps the app port private. The files are in `src/deploy/`, which the Developer role can write.

## Consequences
- Good: a new resource is a change in one reviewed file.
- Good: no image registry and no cloud account.
- Good: a test on the `demo` host ran the services on rootless Podman 4.9.3: healthy, 5 smoke checks pass, no route out for `app`, and `app` came back after `kill -9` with no `sudo`.
- Bad: the host needs Podman and a Compose provider, and each deploy builds the images on it.
- Bad: without user linger and a systemd user unit, the services do not start again after a reboot.
- Bad: the address has a port number, and a public name with a trusted certificate would need 80 and 443.
- Bad: a deploy has a short stop, and one host is one point of failure.
- Bad: option B needs manual host setup. Option C can change its limits or need payment, and can lose the SQLite file.
- Bad: option D was rejected because its operation work is too large for one host.
