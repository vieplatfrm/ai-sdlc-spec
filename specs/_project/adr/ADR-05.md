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

# ADR-05: Keep the client address in proxy with the slirp4netns port handler, and reach app on a Unix socket

## Context and problem statement
On rootless Podman 4.9, a published port on a Compose bridge goes through `rootlessport`. Caddy then sees each client as `10.89.0.2` (D-14).
The rate limit keys on `{remote_host}`, so all clients share 1 limit. 1 client can lock out all users (TH-04 of the plan, project TH-09, REQ-08, REQ-16).
`proxy` must still reach `app`, and `app` and `backup` must keep no route out of the host (REQ-21, ADR-03).

## Decision drivers
- Each client address gets its own rate limit (TH-04, TH-09).
- `app` and `backup` stay on the internal network `backend`, with no route out (REQ-21, ADR-03).
- Only `proxy` accepts connections from outside the host, and `podman port` still shows its 2 ports (REQ-08, TC-56).
- No root right and no host change (ADR-01).
- The rule is in `compose.yaml` and the Caddyfile, so a review and a static test can see it.

## Considered options
- A. `proxy` uses `network_mode: "slirp4netns:port_handler=slirp4netns"`, which keeps the source address. `app` listens on a Unix socket in a shared volume, and Caddy proxies to that socket.
- B. As A, but `proxy` uses `network_mode: pasta`. pasta also keeps the source address.
- C. `proxy` uses `network_mode: host`, and binds 8080 and 8443 on the host directly. `app` is reached on the Unix socket, as in A.
- D. Systemd socket activation: a user socket unit holds 8080 and 8443 and gives them to Caddy (`bind fd/3`). `proxy` stays on `edge` and `backend`.
- E. Caddy as a root service on the host, or a root port forward that keeps the address.
- F. Keep the bridge, and replace the per-client limit with one higher limit for the full site (quality Q1: B).

## Decision outcome
Chosen option: "A", because it is the only option that keeps the address with no root right, keeps the `ports` entries, and keeps `app` with no route out.
The Podman 4.9 documentation says that the slirp4netns port handler keeps the correct source address. `rootlessport` does not.
A container in slirp4netns mode cannot also join a Compose network. So `proxy` reaches `app` on a Unix socket, not on TCP.

The design:
- `proxy`: `network_mode: "slirp4netns:port_handler=slirp4netns,allow_host_loopback=false"`. The `ports` entries stay as they are. Remove the networks `edge` and `backend` from `proxy`.
- Shared volume `run`: `/run/shoplite` in `app` (read and write) and in `proxy`. No other service mounts it.
- `app`: when `APP_SOCKET` is set, listen on that path (`/run/shoplite/app.sock`), not on TCP. Remove an old socket file before `listen`. Set file mode `0660` after `listen`. `config.js` checks the value.
- `app` health check: a `node -e` script with `http.get` and `socketPath`, with 0 spaces in any argument (T-17).
- Caddyfile: `reverse_proxy unix//run/shoplite/app.sock`. The rate limit keys on `{remote_host}`. Caddy does not trust `X-Forwarded-For`, because no `trusted_proxies` is set.
- `app` and `backup` stay on `backend` with `internal: true`. `edge` is not used. Remove it.

Files for T-22, more than the plan lists: `src/server.js` (or the start file of `app`), `src/config.js` and their unit tests.

## Consequences
- Good: each client has its own rate limit. T-22 proves it on rootless Podman with 2 client addresses and a false `X-Forwarded-For`.
- Good: `app` and `backup` have the same block as before (ADR-03). `app` now has no TCP path from any other container.
- Good: `ports` entries stay, so `podman port`, TC-56 and the T-15 check still work.
- Bad: the slirp4netns port handler is slower than `rootlessport`. The p95 load test of P-01 must include `proxy`.
- Bad: `proxy` has its own user-mode network with a route out, as on `edge` before. The REQ-21 limit for `proxy` stays as in ADR-03. `allow_host_loopback=false` blocks it from host services on `127.0.0.1`.
- Bad: the Compose provider sends `network_mode` through the Podman socket. If Podman 4.9 does not accept the option there, T-22 fails on the host. Then use option B, which needs the `passt` package.
- Bad: `app` and `proxy` share 1 volume, and the socket file mode controls access. In rootless Podman, root in `proxy` can open it.
- Bad: `npm start` on a developer machine keeps TCP port 3000, because `APP_SOCKET` is not set there.
- Bad: option B needs `passt`, which the `demo` host may not have, and the Podman 4.9 pasta defaults block access to the host in other ways. It stays the fallback.
- Bad: option C puts `proxy` in the host network. It can reach all host services on `127.0.0.1`, and `podman port` shows no ports.
- Bad: option D needs systemd units outside Compose, and `podman compose` cannot give a socket to a container. Option E needs root (ADR-01).
- Bad: option F gives up TH-04 and TH-09. 1 client can still use the full limit.
- Architecture change: Physical view. `proxy` has its own user-mode network (slirp4netns port handler), not `edge`. `proxy` reaches `app` on a Unix socket in the volume `run`. Update the hosting line and `sa-physical` diagram.
- Architecture change: ADR-03 is updated. Its rule for `app` and `backup` stays.
