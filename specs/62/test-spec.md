---
artifact: test-spec
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  requirements.md: e5a7dbbbe976867e962aada9b4c366a3ea6df548
  plan.md: ca191154b3b26270784170308f59804807f4ee69
  adr-log.md: b975035a4e608821b008ba2617bf3cb0f48406d9
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: A (default)
template: test-spec
section_lines:
  Test cases: 80
  Test data: 20
  How to run: 15
  Coverage: 30
no_na:
  - Summary
  - Test cases
  - Coverage
---

# Test specification: Foundation: deployment base

## Summary
78 test cases: 48 unit, 11 integration and 19 end-to-end. They cover REQ-01..REQ-21, TH-16..TH-24, D-14 and the testable quality targets.
This update follows plan Rework round 5: TC-51 and TC-62 are stricter, and the live run order is new. No ID is new. 1 open question (Q3) uses default A. Availability needs monitoring. The p95 load test is in P-01.
Retired IDs, with the case that holds each: TC-04 (03), TC-07 (08), TC-13 (12), TC-16 (15), TC-21 (77), TC-27 (26), TC-31 (30).

## Test cases
| ID | REQ | Scenario | Level | Expected result |
|---|---|---|---|---|
| TC-01 | REQ-01 | Parse `compose.yaml` | unit | Project name `shoplite`. Services exactly `proxy`, `app`, `backup` |
| TC-02 | REQ-02 | Fake `podman`, `systemctl`, `docker` and `git`, all calls pass (T-18) | unit | Calls in order: `systemctl --user start podman.socket`, `build`, `up -d --wait`, `exec -T app node src/db/seed.js --if-empty`. Each Compose call has the same empty temp `DOCKER_CONFIG`, removed after exit. 0 `docker` calls. Prints `deployed <id>`. Exit 0 |
| TC-03 | REQ-03 | Outline: fake `systemctl` fails, fake `podman compose build`, `up` or seed `exec` fails | unit | Each: exit not 0. No later call. No `deployed` line. The temp `DOCKER_CONFIG` is gone. A `systemctl` failure prints the failed command and gives 0 `podman` calls |
| TC-05 | REQ-03 | Work tree has 1 changed file and 1 new file (plan Q2, TH-23) | unit | Exit 1. 0 `podman` calls |
| TC-06 | REQ-03 | `deploy.sh` runs from a subfolder of the repo | unit | Compose file path resolves from the repo root. Exit 0 |
| TC-08 | REQ-04 | Fake `podman compose up` exits 1 as Compose does at the timeout. Record its arguments | unit | `up` has `--wait` and `--wait-timeout 120`. Exit not 0. No seed call |
| TC-09 | REQ-10 | `app` health check in `compose.yaml`. Run its script against a local Unix socket server that gives 200, then 500 (T-17, T-22) | unit | `http.get` of `/health` with `socketPath` `/run/shoplite/app.sock` (ADR-05). 0 whitespace in each item of `healthcheck.test`. Exit 0 on 200, exit 1 on 500. Interval 5 s, timeout 1 s, retries 3, start period 10 s |
| TC-10 | REQ-05 | Fake `git rev-parse --short HEAD` gives `abc1234` | unit | Output has `commit abc1234`. Each `podman compose` call has `SHOPLITE_COMMIT=abc1234` |
| TC-11 | REQ-05 | Image names in `compose.yaml` and label in `app.Dockerfile` | unit | `shoplite-app:${SHOPLITE_COMMIT}`, `shoplite-proxy:${SHOPLITE_COMMIT}`. Label `org.opencontainers.image.revision` |
| TC-12 | REQ-06 | Outline: `seed.js --if-empty` on a catalog with 3 products, then on an empty catalog | unit | Each exit 0. 3 products: same rows, same values, 0 writes. Empty: seed products inserted |
| TC-14 | REQ-06 | Volumes in `compose.yaml` | unit | Named volume `data` at `/data` in `app` and `backup`. `DB_PATH=/data/catalog.db` |
| TC-15 | REQ-07 | Outline: temp `HOME` without, then with, `~/.config/shoplite/demo.env` | unit | Without: exit 0, a note is printed, no `--env-file` argument. With: each `podman compose` call has `--env-file <path>` |
| TC-17 | REQ-08 | `ports` in `compose.yaml` with `HTTP_PORT` and `HTTPS_PORT` unset (TH-17, T-16 regression) | unit | Only `proxy` has `ports`: the values resolve to `8080:80` and `8443:8443`. No `network_mode: host` |
| TC-18 | REQ-09 | Restart policy in `compose.yaml` | unit | `restart: unless-stopped` on all 3 services |
| TC-19 | REQ-11 | Smoke against local servers where all checks pass. The fake shop returns `products` as the real API does | unit | 5 `PASS` lines in order `health`, `products`, `cart page`, `redirect`, `thin page`. Exit 0 |
| TC-20 | REQ-11 | Check list in `smoke.js` | unit | 5 named functions. A test adds 1 function and gets 6 lines (Maintainability) |
| TC-22 | REQ-12 | Outline: `/health` 500 or `status` not `ok`, `/cart` 404, redirect 200 or to `http` or to another host, thin page with no "ShopLite", 0 or 2 links, or "checkout" text | unit | `FAIL <name>` for that check only. Exit 1 |
| TC-23 | REQ-12 | A check throws (connection refused) | unit | `FAIL <name>: <reason>`. Later checks run. Exit 1 |
| TC-24 | REQ-13 | Server holds each request and never answers | unit | Each request ends at 5 s. Run ends in 30 s or less. Exit 1 |
| TC-25 | REQ-13 | Server answers each check after 4.9 s (fake timer at 30 s) | unit | Run stops at 30 s. Checks not done are `FAIL`. Exit 1 |
| TC-26 | REQ-14 | Parse the `require` and `import` calls of `smoke.js`. Then run a copy in a temp folder with no `node_modules` | unit | Each module is in `module.builtinModules`. The copy starts and runs the checks, with no module error |
| TC-28 | REQ-15 | TLS options function: `localhost`, `example.org`, `localhost.example.org`, `127.0.0.1`, `localhost.` | unit | `rejectUnauthorized` is `false` only for `localhost` |
| TC-29 | REQ-15 | Local HTTPS server with a self-signed certificate: connect as `localhost`, then as `example.org` (`servername` and `lookup` to `127.0.0.1`) (TH-16) | unit | `localhost`: accepted. `example.org`: `FAIL` with a certificate error, exit 1 |
| TC-30 | REQ-16 | supertest `GET`, `POST`, `PUT`, `DELETE` on `/foundation` | unit | `GET`: 200, `text/html`, "ShopLite", exactly 1 link to `/products`, viewport tag. Other methods: 405 |
| TC-32 | REQ-16 | `createApp` with and without a repository | unit | `GET /foundation` is 200 in both |
| TC-33 | REQ-17 | Thin page HTML | unit | 0 matches of "checkout", "payment", "order" in text, `href` and `action`. 0 forms, 0 scripts |
| TC-34 | REQ-18 | `runBackup` on 5 products and 2 orders | unit | 1 file `shoplite-YYYY-MM-DD.db`. 5 products, table `orders` with 0 rows. Other tables equal |
| TC-35 | REQ-18 | `runBackup` on a database with no `orders` table | unit | Copy with all tables. No error |
| TC-36 | REQ-18 | Search the copy bytes for a unique order marker (TH-19) | unit | 0 matches (`VACUUM` done) |
| TC-37 | REQ-18 | Runs at 23:59:59Z, again at 23:59:59Z, then at 00:00:00Z next day (fake clock) | unit | 1, 1, then 2 copies |
| TC-38 | REQ-18 | Copy fails (folder not writable). Source file hash before and after | unit | No final-name file. Log has no row data. Retry at the next hour. Source unchanged |
| TC-39 | REQ-19 | Outline: 0, 6, 7, 10 copies exist, then 1 new copy | unit | 1, 7, 7, 7 copies. The oldest go. Other files stay |
| TC-40 | REQ-19 | `BACKUP_KEEP`: unset, 1, 365, 0, 366, -1, "abc" | unit | 7, 1, 365 apply. Others stop the start |
| TC-41 | REQ-19 | Log options in `compose.yaml` (TH-21) | unit | `json-file`, `max-size: 10m`, `max-file: 3` on all 3 services |
| TC-42 | REQ-20 | `app.Dockerfile` and `app.Dockerfile.dockerignore` (TH-18, TH-22, TH-24) | unit | Each Node base is `docker.io/library/node:22.x.y-bookworm-slim` with a real patch version (ADR-04). `npm ci --omit=dev`. `USER node`. Ignore `.git`, `.env*`, `*.db`, `tests`. No secret in `ENV` or `ARG` |
| TC-43 | REQ-21 | Networks and volume `run` in `compose.yaml` (ADR-03, ADR-05) | unit | `backend` has `internal: true`. `app`, `backup` only on `backend`. No network `edge`. `proxy` has no `networks` and has `network_mode` `slirp4netns:port_handler=slirp4netns,allow_host_loopback=false`. Only `app` and `proxy` mount `run`, at `/run/shoplite` |
| TC-44 | REQ-01 | `@REQ-01` `podman compose -f src/deploy/compose.yaml config --services` (T-21) | integration | Exactly `proxy`, `app`, `backup` |
| TC-45 | REQ-03 | `@REQ-03` real Podman build fails (temp repo, Dockerfile step `RUN false`) | integration | Exit not 0. No container starts |
| TC-46 | REQ-04 | `@REQ-04` temp repo where `/health` gives 500, on free proxy ports | integration | Exit not 0 at 120 s or less after the start of `up`. The cause is the unhealthy `app`, not a port conflict |
| TC-47 | REQ-10 | `@REQ-10` supertest `GET /health` | integration | 200, `status` `ok`, in 1 s or less |
| TC-48 | REQ-20 | File list and config of the app image that Podman built (TH-18) | integration | No `.git`, `.env`, `*.db`, `tests`. User `node`, uid not 0. No secret in `Env` |
| TC-49 | REQ-02 | `npm audit` and pinned Caddy version (TH-24) | integration | 0 high or critical findings. Caddy tag has a patch version |
| TC-50 | REQ-16 | `@REQ-16 @REQ-17` Cucumber on `createApp` | integration | 200, "ShopLite", 1 link, 0 shop elements |
| TC-51 | REQ-18 | `backup` container starts on Podman. Before it starts, volume `data` holds 5 products and 2 orders (plan Rework round 5, D-05) | integration | 1 copy in volume `backups`. The copy holds 5 products and 0 order rows. A copy of an empty database is not a pass |
| TC-52 | REQ-02 | `@REQ-02` deploy on a clean `demo` host, with rootless Podman and no `sudo` | e2e | Exit 0. `podman compose ps` shows 3 running services. `app` healthy. 10 min or less |
| TC-53 | REQ-05 | `@REQ-05` after a deploy, inspect images | e2e | Tag and label equal the printed commit ID |
| TC-54 | REQ-06 | `@REQ-06` 3 products stored by a Podman deploy. Deploy same commit, then an earlier commit that has T-18, then current again (plan Q5) | e2e | Each exit 0 in 10 min or less. 3 products stay (Flexibility) |
| TC-55 | REQ-07 | `@REQ-07` temp `HOME`, ports from 1024 up in the environment: deploy with no file, then with `SITE_ADDRESS=shoplite.localhost` (no port) in `demo.env` | e2e | Each exit 0. `proxy` has the value from the file |
| TC-56 | REQ-08 | `@REQ-08` part 1, on the `demo` host: read the published ports of each `shoplite` container with `podman port`. Part 2, from another host: run the T-15 check against the 2 configured ports and 3000 (TH-17) | e2e | Only `proxy` publishes, and only the configured HTTP and HTTPS ports. Both accepted, 3000 refused. Without part 2, TC-56 is not a pass. A part 2 run on the `demo` host is not a pass (quality report D-13) |
| TC-57 | REQ-09 | `@REQ-09` kill the `app` process with `kill -9` through `podman unshare`, with no `sudo` | e2e | `GET /health` 200 in 60 s or less |
| TC-58 | REQ-09 | `podman compose stop app`, then wait 90 s | e2e | `app` stays stopped |
| TC-59 | REQ-11 | `@REQ-11` smoke after the deploy, with no port variables in the shell (T-12 Definition of Done) | e2e | 5 `PASS`, 0 `FAIL`. Exit 0 |
| TC-60 | REQ-12 | `@REQ-12` delete all products in a test copy, then smoke | e2e | `FAIL products`. Exit 1 |
| TC-61 | REQ-13 | `@REQ-13` time 5 smoke runs | e2e | Each 30 s or less |
| TC-62 | REQ-15 | `@REQ-15` smoke with `SMOKE_BASE_URL=https://example.org:<port>`, mapped to a TLS listener on the `demo` host. The listener completes the handshake with a self-signed certificate for `example.org` (D-15, Q3) | e2e | HTTPS checks `FAIL`, and the error names the failed certificate check. Exit 1. A `tlsv1 alert`, a refused connection or a timeout is not a pass |
| TC-63 | REQ-16 | Thin page on `HTTPS` in Chrome, Edge, Firefox, WebKit at 360 px | e2e | 200 over HTTPS. No horizontal scroll (Compatibility) |
| TC-64 | REQ-20 | `@REQ-20` secret scan with `gitleaks` (T-13) of repo history, service logs, `/app` of the app image and `/etc/caddy` of the proxy image. Owner of `/data` (T-13) | e2e | All 4 scans run with 0 findings. A missing `gitleaks` or a scan that cannot run fails the test, never skips it. `/data` owned by `node` (TH-22) |
| TC-65 | REQ-21 | `app` and `backup` connect to `example.org:443` and `1.1.1.1:443`. `proxy` connects to a test listener on host `127.0.0.1`, direct and through `10.0.2.2` (ADR-05) | e2e | Each fails in 5 s or less. The listener gets 0 connections from `proxy`, and 1 from a control client on the host |
| TC-66 | REQ-21 | `@REQ-21` start smoke with async `spawn`. Read `/proc/net/tcp` and `tcp6` of `app`, `backup`, `proxy` each 0.5 s during the run, and once after it ends (T-14) | e2e | Each service has 1 or more good samples. 0 remote addresses outside the `demo` host |
| TC-67 | REQ-08 | Outline: `HTTP_PORT`/`HTTPS_PORT` = 9080/9443, 9080/unset, unset/9443, empty/empty | unit | Published `9080:80` + `9443:9443`, `9080:80` + `8443:8443`, `8080:80` + `9443:9443`, `8080:80` + `8443:8443` |
| TC-68 | REQ-08 | `proxy` environment in `compose.yaml` and the Caddyfile (T-22) | unit | `PUBLIC_HTTPS_PORT=${HTTPS_PORT:-8443}`. No `HTTPS_PORT` passed. Site ends with `:{$PUBLIC_HTTPS_PORT:443}`. Upstream `unix//run/shoplite/app.sock`. Rate limit key `{remote_host}`. No `trusted_proxies` |
| TC-69 | REQ-08 | Real proxy on Podman with a test upstream on a Unix socket: `PUBLIC_HTTPS_PORT` differs from `https_port`. Send HTTP, then HTTPS on the public port (T-21, T-22) | integration | `Location` is `https://localhost:<public port>/`. HTTPS on that port answers |
| TC-70 | REQ-11 | Outline for each port: environment and file, file only (with comments and a quoted value), neither (T-16 regression) | unit | Environment value, file value (as Compose reads it), then default 8080 or 8443, the same as in `compose.yaml` |
| TC-71 | REQ-11 | `demo.env` in a temp `HOME` sets the ports of 2 local servers. Run smoke (F-01 regression) | unit | Smoke calls those 2 ports. 5 `PASS`. Exit 0 |
| TC-72 | REQ-12 | Outline: public HTTPS 8443 with `Location` port 8443, none, 443. Public 443 with none, 443, 8443 | unit | 8443: only 8443 passes. 443: none and 443 pass. Others `FAIL redirect`, exit 1 |
| TC-73 | REQ-11 | `SMOKE_BASE_URL` set, with a moved `HTTP_PORT` | unit | HTTPS checks use `SMOKE_BASE_URL`. The redirect check uses `HTTP_PORT` |
| TC-74 | REQ-02 | Helper in `tests/deploy/host.js`: temp `HOME` with and without `demo.env` (T-19) | unit | Engine `podman`, empty `DOCKER_CONFIG`. With file: `--env-file <path>` and the file ports. Without: no `--env-file`, ports 8080 and 8443 |
| TC-75 | REQ-02 | `demo.env` moves the ports to 2 free ports from 1024 up, not 8080 or 8443. Deploy, then smoke (F-01 regression). No service on 80 or 443 is necessary | e2e | Both exit 0. `proxy`, `app`, `backup` run. 5 `PASS` on the moved ports |
| TC-76 | REQ-11 | Smoke `products` check against the real `createApp` with 1 product (F-01 regression, T-12) | integration | `PASS products`. The same test fails on the code before T-12 |
| TC-77 | REQ-12 | Outline: body with `items` only, `products` missing, `products` null, `products` not an array, `products: []` | unit | `FAIL products: <reason>` each. The other 4 checks run. Exit 1 |
| TC-78 | REQ-20 | Fake command runner, no Podman. Outline: `gitleaks` missing, a scan or image export (`podman create`, `cp`, `rm`) cannot run, 1 finding in each of the 4 targets, 0 findings (F-02 regression, T-20) | unit | Only 0 findings in all 4 targets pass. Each other case fails and names the cause or target. No call uses `docker` |
| TC-79 | REQ-21 | Real child process, fake sampler. Outline for `app`, `backup`, `proxy`: outside address only while the child runs, outside address only after it ends, 0 good samples, local addresses only (F-03 regression) | unit | Only local addresses pass. Each other case fails and names the service. The `proxy` case during the run fails before T-14 |
| TC-80 | REQ-08 | T-15 check with local TCP servers and a fake connector, no Podman. Outline: `SHOPLITE_HOST`, `HTTP_PORT` or `HTTPS_PORT` missing or empty, HTTP refused, HTTPS refused, 3000 accepted, 3000 timeout, 3000 other error, all correct (TH-17) | unit | Only all correct exits 0. A missing value fails, with no fallback to a default port. Each other case exits 1 and names the port and the result or error code |
| TC-81 | REQ-08 | On the `demo` host with `net.ipv4.ip_unprivileged_port_start` 1024: deploy with `HTTP_PORT=80`, then with `HTTPS_PORT=443`, each in a temp `HOME` | e2e | Each exit not 0, with no `deployed` line. The output names a failure to publish the port |
| TC-82 | REQ-19 | Log settings of the 3 running Podman containers, from `podman inspect` (TH-21, decided Q2: A) | e2e | Each service has a log size limit of 10 MB or less. The test prints the driver and whether `max-file: 3` applies |
| TC-83 | REQ-10 | Start `app` in a temp folder. Outline: `APP_SOCKET` unset, valid path, valid path with an old socket file from a killed process, invalid value (ADR-05, REQ-09 restart path) | unit | Unset: TCP listener as before. Valid: `GET /health` 200 on the socket, mode `0660`, no TCP listener. Old file: replaced, same result. Invalid: `config.js` stops the start |
| TC-84 | REQ-08 | T-22 regression for D-14, on rootless Podman: real Compose file, own project name, free ports, limit 3. Clients A and B have different source addresses. A sends 4 requests, B sends 1, then A sends 1 with a false `X-Forwarded-For` | integration | A: 200, 200, 200, 429. B: 200 on its first request. A with the false header: 429. Fails on `7c2453b`. If the test cannot get 2 source addresses, it fails |
| TC-85 | REQ-16 | On the deployed `demo` with the real limit: host 1 requests `/foundation` until it gets 429. Host 2, with another address, then requests it (plan Rework round 4, step 4) | e2e | Host 1: 429. Host 2: 200 with "ShopLite" while host 1 still gets 429. A run from 1 host is not a pass |

## Test data
| Data set | Content | Source |
|---|---|---|
| Catalog | 3 products for TC-12 and TC-54. 5 products and 2 orders for TC-34. 1 product for TC-76 | Test helper, temp SQLite file |
| Order marker | Order rows with the text `ORDER-MARKER-62` | Test helper |
| Fake tools | `podman`, `systemctl`, `git` shell stubs, and a `docker` stub that must get 0 calls. All stubs log arguments and exit with a set code | `tests/deploy/fakes/` |
| Smoke servers | Local HTTP and HTTPS servers with one route set for each case. Self-signed certificate | Made at test start with `node:crypto` |
| Backups | 0, 6, 7 and 10 empty copies with dates in the name | Temp folder |
| Host files | `demo.env` with `HTTP_PORT` and `HTTPS_PORT` | Temp `HOME`. Never change the real file |
| Scan, socket and port fakes | A command runner with a set result for each scan. A sampler with set remote addresses for each service and phase. Local TCP servers and a connector with set error codes for TC-80. Findings are made-up text, not real secrets | `tests/deploy/*.test.js` |
| Client addresses | 2 source addresses that Caddy sees as different. Use non-loopback addresses if slirp4netns rewrites loopback sources. 2 hosts for TC-85 | Test helper. A person for TC-85 |
| Bad repos | Temp git clone with `RUN false` or a `/health` that gives 500 | Test helper |

- Unit = Node test runner in one process. It uses static file reads, temp SQLite files, fake `podman`, `systemctl` and `git` on `PATH`, and local servers. Integration = Cucumber + supertest on `createApp`, or one real Podman build (Podman-gated). End-to-end = real deploy on the `demo` host. There, `HTTP` and `HTTPS` mean the 2 proxy ports (8080 and 8443, or the values in the host file).
- The fake shop of the smoke tests uses the API field `products`, not `items`. TC-76 uses no fake shop.
- Use a fake clock for backup days and smoke limits. TC-24, TC-46 and TC-57 alone wait in real time.
- Each smoke and deploy unit test uses a temp `HOME` and clears `HTTP_PORT` and `HTTPS_PORT`.
- TC-66 counts private addresses as inside the host and samples only TCP (D-12). A pass does not prove that LAN or UDP traffic is absent.
- Use no real secret and no production data. Make a test copy of the volume before TC-60.

## How to run
1. Run `npm ci` with Node 22. Run unit tests: `npm test`. They include TC-26 and TC-39.
2. Run the Cucumber features: `npx cucumber-js`. One REQ: `npx cucumber-js --tags @REQ-15`.
3. Run `node --test tests/smoke/smoke.test.js tests/deploy/deploy-script.test.js tests/deploy/host.test.js tests/deploy/secret-scan.test.js tests/deploy/outbound.test.js tests/deploy/remote-ports.test.js`.
4. Run `npm run test:deploy` and `npm run test:proxy` on rootless Podman. They skip with a message when Podman is not there.
5. Run TC-84 by name: `node --test tests/proxy/client-address.test.js`.
6. Run steps 1 to 3 in CI on each PR. `npm test` alone misses `tests/deploy/` and `tests/proxy/` (D-06).
7. Steps 8 to 13 are the live run of plan Rework round 5, at `628dc9f`. A person runs them on the `demo` host, with no viewers.
8. Check `gitleaks` and the ports in `demo.env`. Do the cutover T-18.5. Deploy, then run TC-59. Run TC-53 on the built images.
9. Run TC-54, TC-55, TC-51, TC-60 on a copy of the volume, and TC-61.
10. Run `SHOPLITE_E2E=1 npm run test:deploy` as the deploy user, with no `sudo` and no viewer connected (D-18). Make sure that TC-45 ran.
11. Run TC-62 by hand, as written here (D-15). Run the `proxy` part of TC-65 by hand (D-17).
12. Deploy `628dc9f` again (TC-46 stops the project). Run TC-63. Run TC-85 from 2 hosts.
13. From another host, run TC-56 part 2: `SHOPLITE_HOST=<demo address> HTTP_PORT=<HTTP port> HTTPS_PORT=<HTTPS port> node tests/deploy/remote-ports.js`. Record the client host name (D-13).
14. For each TC, record the commit, the command and the result for QE and the demo. A skip is not a pass.

## Coverage
| REQ | Test cases |
|---|---|
| REQ-01 | TC-01, TC-44 |
| REQ-02 | TC-02, TC-49, TC-52, TC-74, TC-75 |
| REQ-03 | TC-03, TC-05, TC-06, TC-45 |
| REQ-04 | TC-08, TC-46 |
| REQ-05 | TC-10, TC-11, TC-53 |
| REQ-06 | TC-12, TC-14, TC-54 |
| REQ-07 | TC-15, TC-55 |
| REQ-08 | TC-17, TC-56, TC-67, TC-68, TC-69, TC-80, TC-81, TC-84 |
| REQ-09 | TC-18, TC-57, TC-58 |
| REQ-10 | TC-09, TC-47, TC-83 |
| REQ-11 | TC-19, TC-20, TC-59, TC-70, TC-71, TC-73, TC-76 |
| REQ-12 | TC-22, TC-23, TC-60, TC-72, TC-77 |
| REQ-13 | TC-24, TC-25, TC-61 |
| REQ-14 | TC-26 |
| REQ-15 | TC-28, TC-29, TC-62 |
| REQ-16 | TC-30, TC-32, TC-50, TC-63, TC-85 |
| REQ-17 | TC-33 |
| REQ-18 | TC-34, TC-35, TC-36, TC-37, TC-38, TC-51 |
| REQ-19 | TC-39, TC-40, TC-41, TC-82 |
| REQ-20 | TC-42, TC-48, TC-64, TC-78 |
| REQ-21 | TC-43, TC-65, TC-66, TC-79 |

## Open questions
### Q3. Which endpoint gives TC-62 its untrusted certificate?
Why it matters: The `demo` proxy serves `localhost`. It can end a handshake for `example.org` with a TLS alert, and then smoke checks no certificate (D-15).
| Option | Result | Cost |
|---|---|---|
| A. A temporary TLS listener with a self-signed certificate for `example.org` | TC-62 proves that smoke rejects the certificate | A person runs it by hand until a task changes `e2e.test.js` |
| B. The `demo` proxy, and each TLS error is a pass | No manual step | TC-62 can pass with no certificate check. TC-29 is then the only real proof of REQ-15 |
| C. A temporary `shoplite` copy with an `example.org` site and `tls internal` | The test includes Caddy | A second Caddy configuration and more work on the host |
Default used: A
Why the default: The REQ-15 scenario starts from an untrusted certificate, and A is the smallest way to have one.
Reviewer action: choose A, B or C
