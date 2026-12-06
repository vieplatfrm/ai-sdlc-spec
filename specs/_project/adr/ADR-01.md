---
artifact: adr-madr
pbi: _project
status: approved
harness_version: 1.16.2
template_version: 1.1.0
upstream:
  brief.md: 87582c04d29528ec80f7a7cae7032600be699df7
decisions: {}
template: adr-madr
---

# ADR-01: Run ShopLite with Docker Compose on one host

## Context and problem statement
The code repo has a proxy Dockerfile but no deploy method, restart policy or backup.
The brief asks for 99.0% monthly availability on one host with no paid services (G-03, Quality targets).

## Decision drivers
- One command deploys the merged code, and one command proves that it runs.
- The same result on each run, with no paid service.
- A client must not reach the app port directly.

## Considered options
- A. Docker Compose on one existing Linux host, with images built on that host.
- B. Node.js and Caddy as systemd services on the host.
- C. A free tier of a managed platform.
- D. Kubernetes on one node.

## Decision outcome
Chosen option: "A", because it declares the services, volumes, restart policy and network in one file.
The Compose network keeps the app port private. The files are in `src/deploy/`, which the Developer role can write.

## Consequences
- Good: a new resource is a change in one reviewed file.
- Good: no image registry and no cloud account.
- Bad: the host needs Docker, and each deploy builds the images on it.
- Bad: a deploy has a short stop, and one host is one point of failure.
- Bad: option B needs manual host setup. Option C can change its limits or need payment, and can lose the SQLite file.
- Bad: option D was rejected because its operation work is too large for one host.
