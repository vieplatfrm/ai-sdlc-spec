---
artifact: test-spec
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  requirements.md: aa5071445184e35c50d66658637ad79fad868ea1
  plan.md: c47ec8cd2147a35384afd189cbcb8d7e87da0980
  adr-log.md: 362ea235799ca9b1ad7c749b59cadfb94b967acf
decisions:
  Q1: A (default)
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
78 test cases: 52 unit, 10 integration and 16 end-to-end. The REQ-08 change and T-15 rewrite TC-56 and add TC-80. TC-04 and TC-21 are retired: TC-03 and TC-77 hold their cases.
They cover REQ-01..REQ-21, TH-16..TH-24 and the testable quality targets. Availability needs monitoring. The p95 load test is in P-01.
1 open question uses default A.

## Test cases
| ID | REQ | Scenario | Level | Expected result |
|---|---|---|---|---|
| TC-01 | REQ-01 | Parse `compose.yaml` | unit | Project name `shoplite`. Services exactly `proxy`, `app`, `backup` |
| TC-02 | REQ-02 | Fake `docker` and `git`, all calls pass | unit | Calls in order: `build`, `up -d --wait`, `exec -T app node src/db/seed.js --if-empty`. Prints `deployed <id>`. Exit 0 |
| TC-03 | REQ-03 | Outline: fake `docker build` fails, fake `docker up` fails, fake seed `exec` fails | unit | Each: exit not 0. No later call. No `deployed` line. A failed build gives no `up` call |
| TC-05 | REQ-03 | Work tree has 1 changed file and 1 new file (plan Q2, TH-23) | unit | Exit 1. 0 `docker` calls |
| TC-06 | REQ-03 | `deploy.sh` runs from a subfolder of the repo | unit | Compose file path resolves from the repo root. Exit 0 |
| TC-07 | REQ-04 | Fake `docker`: record the `up` arguments | unit | `--wait` and `--wait-timeout 120` |
| TC-08 | REQ-04 | Fake `docker up` exits 1 as Compose does at the timeout | unit | Exit not 0. No seed call |
| TC-09 | REQ-10 | `app` health check in `compose.yaml` | unit | `fetch` of `http://127.0.0.1:3000/health`. Interval 5 s, timeout 1 s, retries 3, start period 10 s |
| TC-10 | REQ-05 | Fake `git rev-parse --short HEAD` gives `abc1234` | unit | Output has `commit abc1234`. Each `docker` call has `SHOPLITE_COMMIT=abc1234` |
| TC-11 | REQ-05 | Image names in `compose.yaml` and label in `app.Dockerfile` | unit | `shoplite-app:${SHOPLITE_COMMIT}`, `shoplite-proxy:${SHOPLITE_COMMIT}`. Label `org.opencontainers.image.revision` |
| TC-12 | REQ-06 | `seed.js --if-empty` on a catalog with 3 products | unit | Exit 0. Same 3 rows, same values. 0 writes |
| TC-13 | REQ-06 | `seed.js --if-empty` on an empty catalog | unit | Exit 0. Seed products inserted |
| TC-14 | REQ-06 | Volumes in `compose.yaml` | unit | Named volume `data` at `/data` in `app` and `backup`. `DB_PATH=/data/catalog.db` |
| TC-15 | REQ-07 | No `~/.config/shoplite/demo.env` (temp `HOME`) | unit | Exit 0. A note is printed. No `--env-file` argument |
| TC-16 | REQ-07 | File exists in temp `HOME` | unit | Each `docker compose` call has `--env-file <path>` |
| TC-17 | REQ-08 | `ports` in `compose.yaml` with `HTTP_PORT` and `HTTPS_PORT` unset (TH-17) | unit | Only `proxy` has `ports`: the values resolve to `80:80` and `443:443`. No `network_mode: host` |
| TC-18 | REQ-09 | Restart policy in `compose.yaml` | unit | `restart: unless-stopped` on all 3 services |
| TC-19 | REQ-11 | Smoke against local servers where all checks pass. The fake shop returns `products` as the real API does | unit | 5 `PASS` lines in order `health`, `products`, `cart page`, `redirect`, `thin page`. Exit 0 |
| TC-20 | REQ-11 | Check list in `smoke.js` | unit | 5 named functions. A test adds 1 function and gets 6 lines (Maintainability) |
| TC-22 | REQ-12 | Outline: `/health` 500 or `status` not `ok`, `/cart` 404, redirect 200 or to `http` or to another host, thin page with no "ShopLite", 0 or 2 links, or "checkout" text | unit | `FAIL <name>` for that check only. Exit 1 |
| TC-23 | REQ-12 | A check throws (connection refused) | unit | `FAIL <name>: <reason>`. Later checks run. Exit 1 |
| TC-24 | REQ-13 | Server holds each request and never answers | unit | Each request ends at 5 s. Run ends in 30 s or less. Exit 1 |
| TC-25 | REQ-13 | Server answers each check after 4.9 s (fake timer at 30 s) | unit | Run stops at 30 s. Checks not done are `FAIL`. Exit 1 |
| TC-26 | REQ-14 | Parse the `require` and `import` calls of `smoke.js` | unit | Each module is in `module.builtinModules` |
| TC-27 | REQ-14 | Copy `smoke.js` to a temp folder with no `node_modules` and run it | unit | It starts and runs the checks. No module error |
| TC-28 | REQ-15 | TLS options function: `localhost`, `example.org`, `localhost.example.org`, `127.0.0.1`, `localhost.` | unit | `rejectUnauthorized` is `false` only for `localhost` |
| TC-29 | REQ-15 | Local HTTPS server with a self-signed certificate: connect as `localhost`, then as `example.org` (`servername` and `lookup` to `127.0.0.1`) (TH-16) | unit | `localhost`: accepted. `example.org`: `FAIL` with a certificate error, exit 1 |
| TC-30 | REQ-16 | supertest `GET /foundation` | unit | 200, `text/html`. "ShopLite". Exactly 1 link to `/products`. Viewport tag |
| TC-31 | REQ-16 | `POST`, `PUT`, `DELETE` on `/foundation` | unit | 405 |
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
| TC-42 | REQ-20 | `app.Dockerfile` and `app.Dockerfile.dockerignore` (TH-18, TH-22, TH-24) | unit | Pinned `node:22.x.y-bookworm-slim`. `npm ci --omit=dev`. `USER node`. Ignore `.git`, `.env*`, `*.db`, `tests`. No secret in `ENV` or `ARG` |
| TC-43 | REQ-21 | Networks in `compose.yaml` | unit | `backend` has `internal: true`. `app`, `backup` only on `backend`. `proxy` on `edge` and `backend` |
| TC-44 | REQ-01 | `@REQ-01` `docker compose -f src/deploy/compose.yaml config --services` | integration | Exactly `proxy`, `app`, `backup` |
| TC-45 | REQ-03 | `@REQ-03` real build fails (temp repo, Dockerfile step `RUN false`) | integration | Exit not 0. No container starts |
| TC-46 | REQ-04 | `@REQ-04` temp repo where `/health` gives 500, on free proxy ports | integration | Exit not 0 at 120 s or less after the start of `up`. The cause is the unhealthy `app`, not a port conflict |
| TC-47 | REQ-10 | `@REQ-10` supertest `GET /health` | integration | 200, `status` `ok`, in 1 s or less |
| TC-48 | REQ-20 | File list and config of the built app image | integration | No `.git`, `.env`, `*.db`, `tests`. User `node`, uid not 0. No secret in `Env` |
| TC-49 | REQ-02 | `npm audit` and pinned Caddy version (TH-24) | integration | 0 high or critical findings. Caddy tag has a patch version |
| TC-50 | REQ-16 | `@REQ-16 @REQ-17` Cucumber on `createApp` | integration | 200, "ShopLite", 1 link, 0 shop elements |
| TC-51 | REQ-18 | `backup` container starts with the test database | integration | 1 copy in volume `backups` |
| TC-52 | REQ-02 | `@REQ-02` deploy on a clean `demo` host | e2e | Exit 0. 3 running services. `app` healthy. 10 min or less |
| TC-53 | REQ-05 | `@REQ-05` after a deploy, inspect images | e2e | Tag and label equal the printed commit ID |
| TC-54 | REQ-06 | `@REQ-06` 3 products stored. Deploy same commit, then earlier commit, then current again | e2e | Each exit 0 in 10 min or less. 3 products stay (Flexibility) |
| TC-55 | REQ-07 | `@REQ-07` temp `HOME`, ports in the environment: deploy with no file, then with `SITE_ADDRESS=shoplite.localhost` (no port) in `demo.env` | e2e | Each exit 0. `proxy` has the value from the file |
| TC-56 | REQ-08 | `@REQ-08` part 1, on the `demo` host: list the published ports of `shoplite`. Part 2, from another host: run the T-15 check against the 2 configured ports and 3000 (TH-17) | e2e | Only `proxy` publishes, and only the configured HTTP and HTTPS ports. Both accepted, 3000 refused. Moved ports pass, with no deviation message. Without part 2, TC-56 is not a pass |
| TC-57 | REQ-09 | `@REQ-09` `sudo kill -9` the host PID of the `app` process | e2e | `GET /health` 200 in 60 s or less |
| TC-58 | REQ-09 | `docker compose stop app`, then wait 90 s | e2e | `app` stays stopped |
| TC-59 | REQ-11 | `@REQ-11` smoke after the deploy, with no port variables in the shell (T-12 Definition of Done) | e2e | 5 `PASS`, 0 `FAIL`. Exit 0 |
| TC-60 | REQ-12 | `@REQ-12` delete all products in a test copy, then smoke | e2e | `FAIL products`. Exit 1 |
| TC-61 | REQ-13 | `@REQ-13` time 5 smoke runs | e2e | Each 30 s or less |
| TC-62 | REQ-15 | `@REQ-15` smoke with `SMOKE_BASE_URL=https://example.org:<HTTPS>` mapped to the host | e2e | HTTPS checks `FAIL` with a TLS error. Exit 1 |
| TC-63 | REQ-16 | Thin page on `HTTPS` in Chrome, Edge, Firefox, WebKit at 360 px | e2e | 200 over HTTPS. No horizontal scroll (Compatibility) |
| TC-64 | REQ-20 | `@REQ-20` secret scan (Q1) of repo history, service logs, `/app` of the app image and `/etc/caddy` of the proxy image. Owner of `/data` (T-13) | e2e | All 4 scans run with 0 findings. A missing `gitleaks` or a scan that cannot run fails the test, never skips it. `/data` owned by `node` (TH-22) |
| TC-65 | REQ-21 | `app` and `backup` connect to `example.org:443` and `1.1.1.1:443` | e2e | Each fails in 5 s or less |
| TC-66 | REQ-21 | `@REQ-21` start smoke with async `spawn`. Read `/proc/net/tcp` and `tcp6` of `app`, `backup`, `proxy` each 0.5 s during the run, and once after it ends (T-14) | e2e | Each service has 1 or more good samples. 0 remote addresses outside the `demo` host |
| TC-67 | REQ-08 | Outline: `HTTP_PORT`/`HTTPS_PORT` = 8080/8443, 8080/unset, unset/8443, empty/empty | unit | Published `8080:80` + `8443:8443`, `8080:80` + `443:443`, `80:80` + `8443:8443`, `80:80` + `443:443` |
| TC-68 | REQ-08 | `proxy` environment in `compose.yaml` and the Caddy site address | unit | `PUBLIC_HTTPS_PORT=${HTTPS_PORT:-443}`. No `HTTPS_PORT` passed. Site ends with `:{$PUBLIC_HTTPS_PORT:443}` |
| TC-69 | REQ-08 | Real proxy: `PUBLIC_HTTPS_PORT` differs from `https_port`. Send HTTP, then HTTPS on the public port | integration | `Location` is `https://localhost:<public port>/`. HTTPS on that port answers |
| TC-70 | REQ-11 | Outline for each port: environment and file, file only (with comments and a quoted value), neither | unit | Environment value, file value (as Compose reads it), then default 80 or 443 |
| TC-71 | REQ-11 | `demo.env` in a temp `HOME` sets the ports of 2 local servers. Run smoke (F-01 regression) | unit | Smoke calls those 2 ports. 5 `PASS`. Exit 0 |
| TC-72 | REQ-12 | Outline: public HTTPS 8443 with `Location` port 8443, none, 443. Public 443 with none, 443, 8443 | unit | 8443: only 8443 passes. 443: none and 443 pass. Others `FAIL redirect`, exit 1 |
| TC-73 | REQ-11 | `SMOKE_BASE_URL` set, with a moved `HTTP_PORT` | unit | HTTPS checks use `SMOKE_BASE_URL`. The redirect check uses `HTTP_PORT` |
| TC-74 | REQ-02 | Helper in `tests/deploy/host.js`: temp `HOME` with and without `demo.env` | unit | With file: `--env-file <path>` and the file ports. Without: no `--env-file`, ports 80 and 443 |
| TC-75 | REQ-02 | Another service holds 80 and 443. `demo.env` moves the ports. Deploy, then smoke (F-01 regression) | e2e | Both exit 0. `proxy`, `app`, `backup` run. 5 `PASS`. The other service still runs |
| TC-76 | REQ-11 | Smoke `products` check against the real `createApp` with 1 product (F-01 regression, T-12) | integration | `PASS products`. The same test fails on the code before T-12 |
| TC-77 | REQ-12 | Outline: body with `items` only, `products` missing, `products` null, `products` not an array, `products: []` | unit | `FAIL products: <reason>` each. The other 4 checks run. Exit 1 |
| TC-78 | REQ-20 | Fake command runner, no Docker. Outline: `gitleaks` missing, a scan or image export cannot run, 1 finding in each of the 4 targets, 0 findings (F-02 regression) | unit | Only 0 findings in all 4 targets pass. Each other case fails and names the cause or target. Missing `gitleaks` and an image finding fail before T-13 |
| TC-79 | REQ-21 | Real child process, fake sampler. Outline for `app`, `backup`, `proxy`: outside address only while the child runs, outside address only after it ends, 0 good samples, local addresses only (F-03 regression) | unit | Only local addresses pass. Each other case fails and names the service. The `proxy` case during the run fails before T-14 |
| TC-80 | REQ-08 | T-15 check with local TCP servers and a fake connector, no Docker. Outline: `SHOPLITE_HOST`, `HTTP_PORT` or `HTTPS_PORT` missing or empty, HTTP refused, HTTPS refused, 3000 accepted, 3000 timeout, 3000 other error, all correct (TH-17) | unit | Only all correct exits 0. A missing value fails, with no fallback to 80 or 443. Each other case exits 1 and names the port and the result or error code |

## Test data
| Data set | Content | Source |
|---|---|---|
| Catalog | 3 products for TC-12 and TC-54. 5 products and 2 orders for TC-34. 1 product for TC-76 | Test helper, temp SQLite file |
| Order marker | Order rows with the text `ORDER-MARKER-62` | Test helper |
| Fake tools | `docker` and `git` shell stubs that log arguments and exit with a set code | `tests/deploy/fakes/` |
| Smoke servers | Local HTTP and HTTPS servers with one route set for each case. Self-signed certificate | Made at test start with `node:crypto` |
| Backups | 0, 6, 7 and 10 empty copies with dates in the name | Temp folder |
| Host files | `demo.env` with `HTTP_PORT` and `HTTPS_PORT` | Temp `HOME`. Never change the real file |
| Scan, socket and port fakes | A command runner with a set result for each scan. A sampler with set remote addresses for each service and phase. Local TCP servers and a connector with set error codes for TC-80. Findings are made-up text, not real secrets | `tests/deploy/*.test.js` |
| Bad repos | Temp git clone with `RUN false` or a `/health` that gives 500 | Test helper |

- Unit = Node test runner in one process. It uses static file reads, temp SQLite files, fake `docker` and `git` on `PATH`, and local servers. Integration = Cucumber + supertest on `createApp`, or one real Docker build (Docker-gated). End-to-end = real deploy on the `demo` host. There, `HTTP` and `HTTPS` mean the 2 proxy ports (80 and 443, or the values in the host file).
- The fake shop of the smoke tests uses the API field `products`, not `items`. TC-76 uses no fake shop.
- Use a fake clock for backup days and smoke limits. TC-24, TC-46 and TC-57 alone wait in real time.
- Each smoke and deploy unit test uses a temp `HOME` and clears `HTTP_PORT` and `HTTPS_PORT`.
- Use no real secret and no production data. Make a test copy of the volume before TC-60.

## How to run
1. Run `npm ci` with Node 22.
2. Run unit tests: `npm test`.
3. Run the Cucumber features: `npx cucumber-js`. One REQ: `npx cucumber-js --tags @REQ-15`.
4. Run the rework tests with no Docker: `node --test tests/smoke/smoke.test.js tests/proxy/proxy.test.js tests/deploy/host.test.js tests/deploy/secret-scan.test.js tests/deploy/outbound.test.js tests/deploy/remote-ports.test.js`.
5. Run the Docker-gated tests: `npm run test:deploy`. They skip with a message when Docker is not there.
6. On the `demo` host, install `gitleaks`. Set the chosen ports in `~/.config/shoplite/demo.env`. For 80 and 443, remove them.
7. On the `demo` host, run `sudo -v`. Then run `SHOPLITE_E2E=1 npm run test:deploy`. Deploy again after the run, because TC-46 stops the project.
8. From another host, run part 2 of TC-56: `SHOPLITE_HOST=<demo address> HTTP_PORT=<HTTP port> HTTPS_PORT=<HTTPS port> node tests/deploy/remote-ports.js`. It needs no Docker and no host file.
9. Record TC-56 (both parts), TC-64 and TC-66 for the demo. A skip is not a pass.
10. Run steps 2 to 5 in CI on each PR. `npm test` alone misses `tests/deploy/` and `tests/proxy/` (quality report D-06). Run steps 6 to 9 after T-15 and before each demo.

## Coverage
| REQ | Test cases |
|---|---|
| REQ-01 | TC-01, TC-44 |
| REQ-02 | TC-02, TC-49, TC-52, TC-74, TC-75 |
| REQ-03 | TC-03, TC-05, TC-06, TC-45 |
| REQ-04 | TC-07, TC-08, TC-46 |
| REQ-05 | TC-10, TC-11, TC-53 |
| REQ-06 | TC-12, TC-13, TC-14, TC-54 |
| REQ-07 | TC-15, TC-16, TC-55 |
| REQ-08 | TC-17, TC-56, TC-67, TC-68, TC-69, TC-80 |
| REQ-09 | TC-18, TC-57, TC-58 |
| REQ-10 | TC-09, TC-47 |
| REQ-11 | TC-19, TC-20, TC-59, TC-70, TC-71, TC-73, TC-76 |
| REQ-12 | TC-22, TC-23, TC-60, TC-72, TC-77 |
| REQ-13 | TC-24, TC-25, TC-61 |
| REQ-14 | TC-26, TC-27 |
| REQ-15 | TC-28, TC-29, TC-62 |
| REQ-16 | TC-30, TC-31, TC-32, TC-50, TC-63 |
| REQ-17 | TC-33 |
| REQ-18 | TC-34, TC-35, TC-36, TC-37, TC-38, TC-51 |
| REQ-19 | TC-39, TC-40, TC-41 |
| REQ-20 | TC-42, TC-48, TC-64, TC-78 |
| REQ-21 | TC-43, TC-65, TC-66, TC-79 |

## Open questions
### Q1. Which tool scans for secret values (REQ-20)?
Why it matters: The scenario names "a secret scanner" but no tool. The tool must be free and run on the `demo` host.

| Option | Result | Cost |
|---|---|---|
| A. `gitleaks` on repo history, image export and logs | Known rules, 1 binary, free | A person installs it on the `demo` host |
| B. A small Node script with regular expressions in `tests/deploy/` | No install | Fewer rules. The team keeps the rules |

Default used: A
Why the default: Known rules find more than a script that the team must keep.
Reviewer action: choose A or B
