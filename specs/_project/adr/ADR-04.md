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

# ADR-04: Use node:22-bookworm-slim, pinned to a patch version, as the app base image

## Context and problem statement
The `app` and `backup` services use one image (Logical view). `better-sqlite3` is a native module (ADR-02).
The base image sets the C library, the build tools and the size. Each later dependency depends on it (REQ-20, TH-22, TH-24).

## Decision drivers
- `better-sqlite3` and later native modules install with the fewest build problems.
- The image runs as a user that is not root (TH-22).
- The same base on each build (TH-24).
- Deploy in 10 minutes or less on the `demo` host.

## Considered options
- A. `node:22-bookworm-slim` (Debian, glibc), pinned to a patch version, with a build stage and a run stage.
- B. `node:22-alpine` (musl), pinned to a patch version.
- C. `gcr.io/distroless/nodejs22-debian12` as the run stage, with a Debian build stage.

## Decision outcome
Chosen option: "A", because glibc is the main target of the prebuilt binaries of native Node.js modules, and Debian packages are easy to add.
The build stage has `python3`, `make` and `g++` for a module with no matching prebuilt binary. The run stage does not.
The run stage starts as the user `node`. The tag has the full Node.js patch version, for example `node:22.x.y-bookworm-slim`.

## Consequences
- Good: `better-sqlite3` and most native modules install with no change.
- Good: the user `node` is in the image, so `USER node` needs no extra step.
- Good: the run stage has a shell, so a person can open the `backup` container to find a problem.
- Bad: the image is larger than option B, about 80 MB more. It is still small enough for the 10 minute deploy.
- Bad: a patch tag can change when the publisher rebuilds it. Pin the image digest too if a build must be exactly the same.
- Bad: a person must update the pinned version for security fixes. Record this in the dev notes.
- Bad: option B can need a source build of native modules, and musl has small differences from glibc. Option C has no shell and adds a second image source.
- Good: the image builds and runs on rootless Podman 4.9 with no change. `USER node` maps to an unprivileged host user, so a container escape gets no root right (ADR-01).
- Bad: Podman can ask which registry to use for a short image name. Write the full name `docker.io/library/node:22.x.y-bookworm-slim` in `app.Dockerfile`, so a build with no terminal does not stop.
- Architecture change: none. The Logical view already says "Same image as `app`" for `backup`.
