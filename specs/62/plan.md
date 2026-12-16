---
artifact: plan
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  requirements.md: e5a7dbbbe976867e962aada9b4c366a3ea6df548
  project:architecture.md: d1141a6e9d1e9f026c2a8f4839b789c7378dbcbc
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: B
  Q4: A (default)
  Q5: A (default)
template: plan
section_lines:
  Design: 40
  Components and interfaces: 30
  Data: 20
  Behaviour: 30
  Threats: 25
  Quality answers: 15
  ADR requests: 15
  Tasks: 40
  Order: 15
  Definition of Done: 12
  Risks: 15
  Open questions: 60
  Rework: 60
optional_sections:
  - Rework
no_na:
  - Summary
  - Design
  - Tasks
  - Definition of Done
---

# Plan: Foundation: deployment base

The detailed design of this PBI and its tasks. It follows `project:architecture.md` (environments, hosting, configuration and secrets). Say only what differs from it.

## Summary
Move the deployment base to rootless Podman, with the default proxy ports 8080 and 8443 (REQ-08, ADR-01).
T-01 to T-15 are merged and built for Docker. T-16 to T-21 are new: 6 small PRs.
The critical path is T-17, T-18, T-19, T-20, then a person cuts over the `demo` host from Docker (Q5).

## Design
- Use the Physical view as it is: one host, environment `demo`, Compose project `shoplite` on rootless Podman 4.9, files in `src/deploy/` (ADR-01, D-06).
- Keep what T-01 to T-15 built: the thin page, the seed flag, the backup job, the images, the 2 networks and the smoke checks.
- Change only the engine-specific parts: port defaults, the health check command, the calls to `docker`, and the tests that read the engine.
- Apply the 3 Podman rules of the Physical view: empty `DOCKER_CONFIG`, no space inside a health check argument, `podman port` for published ports.
- `app` and `backup` stay on the internal network `backend` (ADR-03, REQ-21). The base image stays (ADR-04, REQ-20).

Differences from the project architecture:
- The ignore file of the app image is `src/deploy/app.Dockerfile.dockerignore`, not `.dockerignore`. The build context is the repo root (Q1).
- `deploy.sh` stops when the work tree has changes that are not committed, so the commit tag is true (Q2, REQ-05).
- `deploy.sh` keeps `build` and `up -d --wait` as 2 calls, and does not use `up --build`. A failed build then stops before `up` (REQ-03).

## Components and interfaces
| Component | Change | Interface |
|---|---|---|
| `src/foundation/page.js` | new | `createFoundationRouter()`. `GET /foundation` gives 200 HTML. Other methods give 405 (`catalog/read-only.js`) |
| `src/app.js` | change | Mounts the foundation router with or without a repository |
| `src/db/seed.js` | change | `node src/db/seed.js --if-empty`. Exit 0 and no write when the catalog has data |
| `src/config.js` | change | `BACKUP_DIR` (default `backups`), `BACKUP_KEEP` (default 7, 1 to 365) |
| `src/deploy/backup.js` | new | `runBackup({ dbPath, dir, keep, now })` returns the copy path. `main()` runs it once at start and then each hour, at most 1 copy for each UTC day |
| `src/deploy/app.Dockerfile` | new | Build stage `npm ci --omit=dev`. Run stage as `node`, `CMD ["node", "src/server.js"]`, label `org.opencontainers.image.revision` |
| `src/deploy/compose.yaml` | new | Project `shoplite`. Services `proxy`, `app`, `backup`. Images `shoplite-app:${SHOPLITE_COMMIT}` and `shoplite-proxy:${SHOPLITE_COMMIT}` |
| `src/deploy/deploy.sh` | change (T-18) | `sh src/deploy/deploy.sh`. Calls `systemctl --user` and `podman compose`. Exit 0 or not 0. Prints `commit <id>` |
| `src/deploy/smoke.js` | new | `node src/deploy/smoke.js`. Env `SMOKE_BASE_URL` (default `https://localhost:<HTTPS port>`, port default 8443, T-16). Prints `PASS <name>` or `FAIL <name>: <reason>` |

Compose details:
- `proxy`: ports `${HTTP_PORT:-8080}:80` and `${HTTPS_PORT:-8443}:${HTTPS_PORT:-8443}`, `PUBLIC_HTTPS_PORT=${HTTPS_PORT:-8443}`, `APP_UPSTREAM=app:3000`, `SITE_ADDRESS=${SITE_ADDRESS:-localhost}`, volume `caddy_data`. Networks `edge` and `backend`.
- `app`: no `ports`. `DB_PATH=/data/catalog.db`. Health check with `node -e` and `fetch` on `http://127.0.0.1:3000/health`. The script has 0 spaces. Use interval 5 s, timeout 1 s, retries 3, start period 10 s. Network `backend` only.
- `backup`: volumes `data` and `backups`. Network `backend` only.
- All services: `restart: unless-stopped`, log driver `json-file` with `max-size: 10m` and `max-file: 3`.
- Network `backend` has `internal: true`. It has no route out of the host.

![Components](diagrams/tl-components.svg)

## Data
No table changes and no schema migration. Podman creates its own volumes. It does not read the Docker volumes of the earlier deploys (Q5).

| Volume | Mounted at | Holds |
|---|---|---|
| `data` | `/data` in `app` and `backup` | `catalog.db` with its WAL files. Stays across deploys (REQ-06) |
| `backups` | `/backups` in `backup` | `shoplite-YYYY-MM-DD.db`, newest 7 (REQ-18, REQ-19) |
| `caddy_data` | `/data` in `proxy` | The local certificate authority of Caddy. The certificate stays the same across deploys |

Backup copy rules:
- The copy has all tables. If the table `orders` exists, the copy has 0 rows in it. P-01 adds that table.
- After the delete, `VACUUM` rebuilds the copy, so no deleted order data stays in free pages (REQ-18, project TH-11).
- The job writes `<name>.tmp` and then renames it, so a half copy never has the final name.

## Behaviour
Deploy (`sh src/deploy/deploy.sh`), with `set -eu` (REQ-03):
1. Go to the repo root. Stop with code 1 if `git status --porcelain` shows changes (Q2).
2. Set `SHOPLITE_COMMIT` to `git rev-parse --short HEAD`. Print `commit <id>` (REQ-05).
3. If `~/.config/shoplite/demo.env` exists, add `--env-file <file>`. If not, print a note and continue (REQ-07).
4. Run `systemctl --user start podman.socket`. Set `DOCKER_CONFIG` to a new empty temporary folder. Remove the folder on exit.
5. `podman compose -p shoplite -f src/deploy/compose.yaml build`. A failed build stops the script before any service starts (REQ-03).
6. `podman compose ... up -d --wait --wait-timeout 120`. If `app` is not healthy at 120 s, the script stops (REQ-04).
7. `podman compose ... exec -T app node src/db/seed.js --if-empty`. Existing products stay (REQ-06).
8. Print `deployed <id>` and exit 0 (REQ-02). A host port below 1024 makes step 6 fail (REQ-08).

Smoke (`node src/deploy/smoke.js`) (REQ-11 to REQ-15):
1. Run the checks in order. Each request has a timeout of 5 s. The full run has a limit of 30 s.
2. `health`: `GET /health` is 200 with `status` `ok`. `products`: `GET /api/products` has 1 or more items.
3. `cart page`: `GET /cart` is 200. `redirect`: `GET http://<host>:<HTTP port>/` is 301 or 308 to `https://<host>:<HTTPS port>/`. The ports come from the environment, then the host file, then 8080 and 8443.
4. `thin page`: `GET /foundation` is 200, has "ShopLite", has 1 link to `/products`, and has no "checkout", "payment" or "order" text.
5. TLS: `rejectUnauthorized` is `false` only when the host name is exactly `localhost` (REQ-15).
6. Print one line for each check. Exit 1 if 1 or more checks failed. A check that throws is a failed check.

Backup (REQ-18, REQ-19):
1. At start and then each hour: if no copy for the current UTC day exists, make one.
2. Open the source read-only. Use the `better-sqlite3` backup function to write `<name>.tmp`.
3. Open the copy. Delete order rows if the table exists. Run `VACUUM`. Rename the copy.
4. Delete all copies except the newest `BACKUP_KEEP`. On an error, log the message with no data and try again at the next hour.

Port check from another host (T-15, REQ-08). It needs no Docker, no deploy and no host file:
1. Read `SHOPLITE_HOST`, `HTTP_PORT` and `HTTPS_PORT`. Fail if one is missing. Never use 80 or 443 as a fallback: another service can answer there.
2. Connect to the 2 ports. Each connection must be accepted.
3. Connect to port 3000. It must be refused. A timeout or another error is a failure.
4. Print one result for each port. Exit 1 if 1 or more results are wrong.
5. TC-56 on the `demo` host still proves that only `proxy` publishes, and only these 2 ports.

Restart (REQ-09): Podman starts an exited process again by `restart: unless-stopped`. A stop by a person stays. A host reboot is a known MVP limit.

## Threats
Only the threats that this PBI adds. Project threats TH-01 to TH-15 stay. Local IDs here: TH-16 and up.

| ID | Threat | STRIDE | Control | ASVS |
|---|---|---|---|---|
| TH-16 | The smoke command trusts a fake certificate for a real host name | Spoofing | Skip the certificate check only for the host name `localhost`. Test both cases (REQ-15) | v5.0.0-12.3.2 |
| TH-17 | A client reaches the app port and bypasses TLS and the rate limit | Spoofing | Only `proxy` publishes ports: 1 HTTP and 1 HTTPS. `app` has no `ports` entry. Static test of `compose.yaml`, TC-56 and the T-15 check (REQ-08) | v5.0.0-12.2.1 |
| TH-18 | The image holds `.git`, `.env`, a database file or the tests | Information disclosure | Ignore file excludes them. A test reads the file list of the image (REQ-20) | v5.0.0-13.4.1 |
| TH-19 | A backup copy keeps order rows or their free pages | Information disclosure | Delete order rows, then `VACUUM` the copy. Keep 7 copies (REQ-18, REQ-19) | v5.0.0-14.2.7 |
| TH-20 | A flaw in a container sends data to an outside host | Information disclosure | `app` and `backup` only on the internal network `backend` (REQ-21) | v5.0.0-13.2.4 |
| TH-21 | Logs or backups fill the disk and stop the host | Denial of service | Log rotation 10 MB × 3 for each service. 7 backup copies | v5.0.0-15.2.2 |
| TH-22 | A process in a container gets root rights on the volume | Elevation of privilege | `USER node` in the app image. Volume folders owned by `node` | v5.0.0-15.2.5 |
| TH-23 | A deploy runs code that is not the tagged commit | Repudiation | Stop on a work tree with changes. Tag and label images with the commit. Print the commit (REQ-05) | v5.0.0-16.2.1 |
| TH-24 | A changed package or base image enters the build | Tampering | `npm ci` with the lock file. Pinned base image and Caddy versions | v5.0.0-15.2.4 |

## Quality answers
| Characteristic | Target (from requirements) | How the design meets it |
|---|---|---|
| Functional suitability | 21 of 21 REQ pass. 0 failed smoke checks after each deploy | Each REQ is in a task with a test. T-19 moves the live tests of deploy and smoke to Podman |
| Performance efficiency | Deploy 10 min or less. Smoke 30 s or less. Thin page p95 500 ms at 50 requests/s | Slim base image and `npm ci` cache layer. Smoke limit 30 s. Thin page is static HTML. Load test in P-01 (requirements Q2) |
| Compatibility | Latest 2 versions of 4 browsers, 360 px | Plain HTML with the existing `styles.css` and a viewport tag. No script |
| Interaction capability | 2 commands. Failed check names. No scroll at 360 px | `deploy.sh` and `smoke.js`. One `FAIL <name>` line for each check |
| Reliability | 99.0% each month. App back in 60 s or less | `restart: unless-stopped`, health check, `--wait`, log rotation |
| Security | ASVS L1, HTTPS redirect, only the 2 ports of `proxy` open, 0 secrets | TH-16 to TH-24. No secret in the design. Internal network for `app` |
| Maintainability | 1 function for each new check. 0 packages in `smoke.js` | Check list in `smoke.js`. Built-in modules `node:https` and `node:http` only |
| Flexibility | Rollback is 1 deploy, 10 min or less | Data in a named volume. Seed with `--if-empty`. Images tagged with the commit |
| Safety | N/A: sample shop with made-up data | N/A: no safety risk |

## ADR requests
Round 4 adds 1 request: H-03. ADR-01 and ADR-03 already decide Podman and the internal network on it (PR #112). H-01 and H-02 are done.

| Handoff | Decision needed | Why an ADR |
|---|---|---|
| H-01 | Block run-time network access out of the host for `app` and `backup` with an internal Compose network | Done: ADR-03 |
| H-02 | Choose the app base image: `node:22-bookworm-slim` or `node:22-alpine` | Done: ADR-04 |
| H-03 | Choose how `proxy` gets the real client address on rootless Podman and still reaches `app` (D-14) | It can change the networks of ADR-03, and each later PBI uses this path |

## Tasks
One task gives one PR. Each task lists the REQ tags it covers.

| ID | Task | REQ | Depends on | Size |
|---|---|---|---|---|
| T-01 | Thin page: `src/foundation/page.js` with `GET /foundation`, 405 on other methods, mount in `app.js`. Unit test and feature for the text, the 1 link and 0 shop elements | REQ-16, REQ-17 | none | S |
| T-02 | Seed flag `--if-empty`: exit 0 with no write when the catalog has data. Unit tests for an empty and a full catalog | REQ-06 | none | S |
| T-03 | App image: `app.Dockerfile` (pinned base, `npm ci --omit=dev`, `USER node`, `/data` owned by `node`, commit label) and `app.Dockerfile.dockerignore`. Static unit test of both files | REQ-20 | none | S |
| T-04 | Backup job: `src/deploy/backup.js`, `BACKUP_DIR` and `BACKUP_KEEP` in `config.js`. Unit tests with temp files: copy, 0 order rows, `VACUUM`, 1 copy each day, keep 7 | REQ-18, REQ-19 | none | M |
| T-05 | Compose file: `compose.yaml` with 3 services, networks `edge` and internal `backend`, volumes, health check, restart policy, log rotation. Static unit test of the file | REQ-01, REQ-08, REQ-09, REQ-10, REQ-21 | T-03, T-04 | S |
| T-06 | Deploy command: `deploy.sh` (steps 1 to 7 of Behaviour). Docker-gated tests in `tests/deploy/` and the script `test:deploy` in `package.json` | REQ-02, REQ-03, REQ-04, REQ-05, REQ-06, REQ-07 | T-02, T-05 | M |
| T-07 | Smoke command: `smoke.js` with the 5 checks, time limits and the TLS rule. Unit tests with a local HTTP server and a test of the TLS options function. Test that it loads only built-in modules | REQ-11, REQ-12, REQ-13, REQ-14, REQ-15 | T-01 | M |
| T-08 | End-to-end deploy checks on Docker: deploy then smoke, port 3000 refused, app restart in 60 s, `example.org` certificate rejected, secret scan, outgoing connections record. README deploy section and deployment request rows in the dev notes | REQ-02, REQ-08, REQ-09, REQ-15, REQ-20, REQ-21 | T-06, T-07 | M |
| T-09 | Rework F-01: `compose.yaml` takes the proxy ports from `HTTP_PORT` and `HTTPS_PORT` (defaults 80 and 443). The Caddy site has the public HTTPS port. Regression test: the published ports follow the 2 variables. Files: `src/deploy/compose.yaml`, `src/proxy/Caddyfile`, `tests/unit/compose.test.js`, `tests/unit/proxy-config.test.js`, `tests/proxy/proxy.test.js` | REQ-02, REQ-08 | T-08 | S |
| T-10 | Rework F-01: `smoke.js` finds the 2 ports, and its redirect check compares the port. Regression test: a `demo.env` in a temporary `HOME` moves the ports, and the smoke run calls them. Files: `src/deploy/smoke.js`, `tests/smoke/smoke.test.js` | REQ-02, REQ-11 | T-08 | S |
| T-11 | Rework F-01: the end-to-end tests use the host ports and give the host file to each Compose call. Regression test: the new helper gives `--env-file` and the moved ports. Files: `tests/deploy/host.js`, `tests/deploy/host.test.js`, `tests/deploy/e2e.test.js`, `README.md` | REQ-02, REQ-08 | T-09, T-10 | S |
| T-12 | Rework F-01: the `products` check of `smoke.js` reads the list from `products`, as `GET /api/products` returns it. The fake shop uses the same field. Regression test: the check passes against the real `createApp` with 1 product. It fails before the fix. Files: `src/deploy/smoke.js`, `tests/smoke/smoke.test.js` | REQ-02, REQ-11 | T-11 | S |
| T-13 | Rework F-02: TC-64 fails when `gitleaks` is missing or a scan cannot run. It scans the repo history, the service logs, `/app` of the app image and `/etc/caddy` of the proxy image. Regression test with a fake command runner, no Docker: a missing `gitleaks` fails, and a finding in an image folder fails. Both fail before the fix. Files: `tests/deploy/secret-scan.js`, `tests/deploy/secret-scan.test.js`, `tests/deploy/e2e.test.js` | REQ-20 | T-12 | S |
| T-14 | Rework F-03: TC-66 starts smoke with async `spawn`, so that the sampler runs during the smoke run. It samples `app`, `backup` and `proxy`, takes 1 more sample after smoke ends, and fails if a service has 0 good samples. Regression test with a real child process and a fake sampler, no Docker: an outside address that shows only while the child runs for `proxy` is reported. It fails before the fix. Files: `tests/deploy/outbound.js`, `tests/deploy/outbound.test.js`, `tests/deploy/e2e.test.js` | REQ-21 | T-13 | S |
| T-15 | REQ-08 check from another host, as in Behaviour. Remove the "deviation from REQ-08" message from TC-56. README gives the command. Regression test with local TCP servers, no Docker: missing port variables fail, and an open app port fails. It fails before the change. Files: `tests/deploy/remote-ports.js`, `tests/deploy/remote-ports.test.js`, `tests/deploy/e2e.test.js`, `README.md` | REQ-08 | T-14 | S |
| T-16 | Default proxy ports 8080 and 8443 in `compose.yaml` and in `smoke.js`, in one PR so that they never differ. Regression test: with no variable and no host file, Compose publishes 8080 and 8443 and smoke calls them. It fails before the change. Files: `src/deploy/compose.yaml`, `src/deploy/smoke.js`, `tests/unit/compose.test.js`, `tests/smoke/smoke.test.js`, `tests/deploy/host.test.js` | REQ-08, REQ-11 | T-15 | S |
| T-17 | Health check script with no space in any argument (Podman rule 2). Regression test: no item of `healthcheck.test` contains whitespace, and the script exits 0 on a 200 answer and 1 on a 500 answer. It fails before the change. Files: `src/deploy/compose.yaml`, `tests/unit/compose.test.js` | REQ-04, REQ-10 | T-16 | S |
| T-18 | `deploy.sh` on Podman: steps 4 to 7 of Behaviour. Replace the fake `docker` with a fake `podman` and add a fake `systemctl`. Move TC-45 and TC-46 to Podman. Regression test with the fakes: the socket starts first, each Compose call has an empty `DOCKER_CONFIG`, and `docker` is never called. Files: `src/deploy/deploy.sh`, `tests/deploy/fakes/*`, `tests/deploy/deploy-script.test.js`, `tests/deploy/deploy-docker.test.js` | REQ-02, REQ-03, REQ-04, REQ-05, REQ-06, REQ-07 | T-17 | M |
| T-19 | End-to-end tests on Podman: `host.js` and `e2e.test.js` call `podman`. TC-56 reads ports with `podman port` (rule 3). TC-57 kills with `podman unshare`, with no `sudo`. TC-75 no longer needs another service on 80 and 443. README describes the Podman deploy and the Q5 cutover. Regression test: the helper gives `podman`, the host file and an empty `DOCKER_CONFIG`. Files: `tests/deploy/host.js`, `tests/deploy/host.test.js`, `tests/deploy/e2e.test.js`, `README.md` | REQ-02, REQ-08, REQ-09, REQ-15, REQ-21 | T-18 | M |
| T-20 | Secret scan on Podman: logs through `podman compose`, image export with `podman create`, `podman cp` and `podman rm`. Regression test with the fake runner: all 4 targets are scanned and no call uses `docker`. It fails before the change. Files: `tests/deploy/secret-scan.js`, `tests/deploy/secret-scan.test.js`, `tests/deploy/e2e.test.js` | REQ-20 | T-19 | S |
| T-21 | Move the other gated tests to Podman: the REQ-01 scenario runs `podman compose ... config --services`, and the proxy tests run `podman`. Each skips with a message when Podman is not there. Regression check: the scenario and `npm run test:proxy` run with no skip on a host with Podman and no Docker. Files: `tests/features/deploy/compose.feature`, `tests/steps/compose.steps.js`, `tests/proxy/proxy.test.js` | REQ-01, REQ-08 | T-16 | S |
| T-22 | Rework round 4, D-14: apply the H-03 answer, so that the rate limit of `proxy` counts each client address (TH-04). The person steps for F-05 need this fix. Regression test on rootless Podman, with the real Compose file, its own project name, free ports and limit 3: client A gets 429 on request 4, client B gets 200 on its first request, and A with a false `X-Forwarded-For` stays at 429. It fails on `7c2453b`. Done only when this test passes on rootless Podman: a skip is not a pass. Files: `src/deploy/compose.yaml`, `src/proxy/Caddyfile`, `tests/unit/compose.test.js`, `tests/proxy/client-address.test.js`, and only the files that the ADR names | REQ-16, REQ-08 | T-21, H-03 | M |

Size: S = 1 or 2 commits, M = 3 or 4 commits. Each commit has 300 changed lines or fewer and 10 files or fewer.

## Order
1. T-01 to T-08: the first build, on Docker. Merged
2. T-09 to T-11: rework round 1. Merged
3. T-12: rework round 2. Merged
4. T-13, then T-14: rework round 3. Merged
5. T-15: the REQ-08 check from another host. Merged
6. T-16, then T-17 (both change `compose.yaml`)
7. T-18 (after T-17). T-21 (after T-16) can run in parallel
8. T-19 (after T-18), then T-20 (both change `e2e.test.js`)
9. A person does the cutover of Q5. Then DevOps deploys `develop` and runs smoke
10. QE runs the live tests and the port check from another host. Then the demo runs
11. Round 4: the SA answers H-03, then T-22. Steps 9 and 10 run only after T-22 merges, as in Rework round 4
12. Round 5: no new task. A person does the steps of Rework round 5. Then QE runs, and the demo runs last
13. Round 6: no new task. Step 12 is still open. QE and the demo run again only after a person records the runs, or decides demo Q1: B or C

## Definition of Done
- [ ] Code and tests merged into `develop`, one PR for each task.
- [ ] Every linked scenario passes. A scenario of a REQ in many tasks passes when the last of these tasks merges.
- [ ] Lint and analyzers pass.
- [ ] Commits follow Conventional Commits and have a `Refs:` footer.
- [ ] Each commit has 300 changed lines or fewer and 10 files or fewer.
- [ ] `npm audit` shows 0 high or critical findings.
- [ ] Each threat control of the task (TH-16 to TH-24) has a test.
- [ ] Gated tests skip with a clear message when Podman is not there.
- [ ] T-18: one deploy and one smoke run on rootless Podman on the `demo` host end with code 0, with no `sudo`.
- [ ] T-19: `SHOPLITE_E2E=1 npm run test:deploy` passes on the `demo` host with Podman. A skip of TC-48, TC-56, TC-57, TC-65 or TC-66 is not a pass.
- [ ] T-20: TC-64 runs on the Podman images and logs, and passes. A skip is not a pass.
- [ ] The port check of T-15 passes from another host against the ports of the Podman deploy.

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| The Docker project `shoplite` still runs on the ports in `demo.env` | The first Podman deploy cannot publish its ports | A person does the Q5 cutover before the deploy step |
| `systemctl --user` has no user bus in the shell of the DevOps step | `deploy.sh` stops at step 4 | T-18 prints the failed command. Run the DevOps step in a session of the deploy user |
| User linger is off | Services do not start after a reboot or the last logout | Known MVP limit of the Physical view. A person runs the deploy command again |
| The build through the Podman socket does not read `app.Dockerfile.dockerignore` | Unwanted files under `src/` can enter the image (TH-18) | `COPY` takes only the package files and `src`. TC-48 and TC-64 on the Podman image are the proof |
| Podman does not apply `max-file` of the log options. Not verified | TH-21 can have another limit than 10 MB × 3 | T-19 reads the log settings of the running containers and records them in the dev notes |
| TC-66 treats private addresses as inside the host, and samples only TCP | A LAN, UDP or very short connection can pass | The internal network is the control (ADR-03). QE states the limit (D-12) |
| `develop` mixes Docker tests and a Podman deploy between T-18 and T-20 | Live tests fail in that window | Do not run `SHOPLITE_E2E=1` or the demo before T-20 merges |
| The host firewall drops port 3000 with no answer | The T-15 check fails from another host | A person lets port 3000 refuse. The output names the port and the error code |
| A rollback to a commit before T-18 runs the Docker `deploy.sh` | The rollback starts other containers with other volumes | Stop the Podman project first. See Q5 |

## Open questions
### Q1. Which name has the ignore file of the app image?
Why it matters: The build context is the repo root. Docker reads `.dockerignore` only at the context root, or `<Dockerfile name>.dockerignore` next to the Dockerfile.

| Option | Result | Cost |
|---|---|---|
| A. `src/deploy/app.Dockerfile.dockerignore` | Docker uses it. All deploy files stay in `src/deploy/` | The name differs from the Physical view text |
| B. `.dockerignore` at the repo root | The usual name | The file is outside `src/`. The Developer role may not write it |
| C. `src/deploy/.dockerignore` as the architecture says | Same name as the Physical view | Docker ignores it. `.git` and `.env` can enter the image (TH-18) |

Default used: A
Why the default: It is the only option that works and stays in the Developer write paths.
Reviewer action: choose A, B or C

### Q2. What does the deploy command do when the work tree has changes that are not committed?
Why it matters: The image tag says a commit. A changed file makes the tag false (REQ-05, TH-23).

| Option | Result | Cost |
|---|---|---|
| A. Stop with code 1 | The tag is always true | A person must commit or discard the changes first |
| B. Continue and tag `<commit>-dirty` | The deploy always runs | A deployed image can match no commit |

Default used: A
Why the default: The DevOps step deploys a clean merged branch, so A has no cost there.
Reviewer action: choose A or B

### Q3. Which ports does REQ-08 permit when the `demo` host moves the proxy ports?
Why it matters: REQ-08, the Security target and the Physical view named only ports 80 and 443. The reviewer chose other ports (`deployment.md` Q1: B). PR #104 then decided B.

| Option | Result | Cost |
|---|---|---|
| A. Defaults stay 80 and 443. This host sets 2 other ports for `proxy` | The deploy can run. Only `proxy` publishes ports, and `app` stays closed | REQ-08 does not pass word for word on this host |
| B. As A, and a person first changes REQ-08 to "the 2 proxy ports" | The demo checks a true requirement | A requirements change and an architecture update before the demo |
| C. A person frees ports 80 and 443. Skip T-09 to T-11 | No change to code or requirements | The other service on the host must stop or move |

Default used: B
Why the default: A person merged the REQ-08 change in PR #104. The architecture has the same rule.
Reviewer action: B

### Q4. Does round 2 also fix the major test defects D-03 and D-04 of the quality report?
Why it matters: TC-64 and TC-66 cannot prove REQ-20 and REQ-21. The open finding F-01 does not name them.

| Option | Result | Cost |
|---|---|---|
| A. No. Plan only the work for F-01 | Round 2 stays small | The next demo can fail REQ-20 and REQ-21, and need round 3 |
| B. Yes. Add 1 task for TC-64 and 1 task for TC-66 | The next demo can have proof for REQ-20 and REQ-21 | 2 more PRs for defects that are not demo findings |

Default used: A
Why the default: A rework round plans tasks for the open findings of the demo.
Reviewer action: choose A or B

### Q5. How does the `demo` host change from the Docker deployment to Podman?
Why it matters: Docker still runs `shoplite` on 7556 and 8556, with its own volumes. Podman cannot read these volumes (REQ-06).

| Option | Result | Cost |
|---|---|---|
| A. A person stops the Docker project with no `-v`. The first Podman deploy seeds a new catalog | No migration code. The Docker volumes stay for a rollback | Products and backups from Docker are not in Podman. REQ-06 holds only between Podman deploys |
| B. Add a task that copies `data` and `backups` into the Podman volumes before the first deploy | All stored products and copies move | 1 more PR for code that runs once, and file owner mapping in rootless Podman |

Default used: A
Why the default: The catalog is made-up seed data, and A deletes nothing.
Reviewer action: choose A or B

## Rework

### Round 1 (demo 9394c77)
| Finding | Tasks | Cause |
|---|---|---|
| F-01 | T-09, T-10, T-11 | Another container (`ecommerce-control-plane`) holds host ports 80 and 443. `compose.yaml` fixes `proxy` to these ports |

- `backup` did not run for the same cause: the failed start of `proxy` stopped `docker compose up`. It needs no task of its own.
- The 404 answers came from the other service. `smoke.js` and `e2e.test.js` also assume ports 80 and 443.

Design change. It replaces the `proxy` ports in Compose details:
- Ports: `${HTTP_PORT:-80}:80` and `${HTTPS_PORT:-443}:${HTTPS_PORT:-443}`. `compose.yaml` passes `PUBLIC_HTTPS_PORT` to `proxy`, with the value `${HTTPS_PORT:-443}`. Do not pass `HTTPS_PORT` to `proxy`: the Caddyfile already uses that name for `https_port`.
- The Caddy site address gets the suffix `:{$PUBLIC_HTTPS_PORT:443}`, so that the HTTP redirect names the public port.
- This redirect behaviour is not proven. The proxy test of T-09 sets a public port that differs from `https_port` and checks `Location`.
- The proxy test that exists must set `PUBLIC_HTTPS_PORT` to its HTTPS port.
- `smoke.js` reads each port from the environment, then from `~/.config/shoplite/demo.env`, then uses 80 or 443. It uses built-in modules only (REQ-14). `SMOKE_BASE_URL` still replaces the HTTPS address. The redirect check always uses the HTTP port. In `e2e.test.js`, the health request uses the `get` function of `smoke.js`, because `fetch` rejects the local certificate.

A person does this on the `demo` host before the next deploy: (1) Check that ports 8080 and 8443 are free. If they are not, select 2 other free ports. Do not use 3000. (2) Write `HTTP_PORT=8080` and `HTTPS_PORT=8443` in `~/.config/shoplite/demo.env`. (3) Install `gitleaks`, so that TC-64 scans for secrets (deployment request T-08.1).

After the deploy, the thin page is at `https://localhost:8443/foundation`.

### Round 2 (demo f9aa695)
| Finding | Tasks | Cause |
|---|---|---|
| F-01 | T-12, and the person steps below | `~/.config/shoplite/demo.env` did not set the 2 ports, so `proxy` used port 80. After that, D-01 makes the `products` check fail |

- The port conflict needs no new code. T-09 to T-11 are merged, but the person steps of round 1 were not done.
- `proxy` and `backup` stayed in state `Created` for the same cause. The 404 answers did not come from ShopLite.
- D-01 is a code bug: `smoke.js` reads `items`, but the API returns `products`. T-12 fixes it.
- D-02 to D-09 of the quality report get no task in this round (Q3, Q4).

A person does this on the `demo` host. Do steps 1 to 4 before the next deploy step starts: (1) Check that ports 8080 and 8443 are free. If they are not, select 2 other free ports. Do not use 3000. (2) Write `HTTP_PORT=8080` and `HTTPS_PORT=8443` in `~/.config/shoplite/demo.env` of the user who runs the deploy. (3) Install `gitleaks` (deployment request T-08.1). (4) Decide Q3. With moved ports, REQ-08 is not true word for word, so the demo can fail it. (5) Before `SHOPLITE_E2E=1 npm run test:deploy`, run `sudo -v` (deployment request T-11.1). (6) These tests stop the `shoplite` project (TC-46). Run the deploy again after them, before the demo.

### Round 3 (demo a7eb503)
| Finding | Tasks | Cause |
|---|---|---|
| F-01 | needs a person. No task | The code does what Q3 A says: `demo.env` moves `proxy` to 7556 and 8556. Only a host change or a REQ-08 change can close it (D-02) |
| F-02 | T-13, and person steps 2 and 3 | TC-64 returns with no failure when `gitleaks` is missing, and it has no image file scan (D-03) |
| F-03 | T-14, and person step 3 | `spawnSync` blocks the event loop, so the sampler of TC-66 does not run during smoke (D-04) |

A person does this on the `demo` host:
1. F-01: choose one. (a) Free ports 80 and 443, remove the 2 port variables from `demo.env` and deploy. (b) Change REQ-08 to "the 2 proxy ports" and update the architecture. (c) Accept the deviation at the demo gate. Then run TC-56 from another host.
2. F-02: install `gitleaks` (T-08.1). After T-13, TC-64 fails without it.
3. F-02, F-03: after T-14 merges, run `sudo -v`, then `SHOPLITE_E2E=1 npm run test:deploy`. Record TC-64 and TC-66 for the demo. Deploy again after the run (TC-46 stops the project).

### Round 4 (demo 823ad7a)
| Finding | Tasks | Cause |
|---|---|---|
| F-05 | needs a person. No task for F-05 itself. T-22 must merge first | No observation of the app exists: the harness blocks the demo role from `localhost`. The demo asks for no code task. D-14 is live and needs a fix and a new deploy before the proof (demo Q1: A, quality Q1: A) |

T-22 fixes D-14: Caddy sees each client as `10.89.0.2`, so all clients share 1 limit. The proxy tests use `--network host` and do not see it.
If the H-03 method changes loopback source addresses, the T-22 test uses 2 other client addresses. D-02, D-10 and the minor defects get no task.

A person does this, in this order:
1. Until T-22 is deployed, give the URL to no viewer (deployment Q1: A).
2. After T-22 merges, do the cutover T-18.5: stop the Docker project `shoplite`, with no `-v`. Then DevOps deploys `develop` and runs smoke.
3. Run `SHOPLITE_E2E=1 npm run test:deploy`. It stops the project (TC-46), so deploy again after it.
4. Run TC-56 part 2 from another host and the manual cases of D-07. From 2 hosts, check that a 429 for 1 host does not block the other. Run QE again.
5. F-05: run the demo scenarios on `https://localhost:8443` and record the commit and the results. For an agent run, first allow `localhost:8080` and `localhost:8443` for the demo role (demo Q1: B).

### Round 5 (demo ac53c5f)
| Finding | Tasks | Cause |
|---|---|---|
| F-06 | needs a person. No task | 18 REQ have no demo proof on `628dc9f`. No app defect was seen, and the demo asks for no code task. A demo run that only reads, with QE results as citations, gives the same REWORK |

A person does this at `628dc9f` on the `demo` host, and records the commit, command and result for each REQ (demo Q1: A):
1. Keep viewers out (deployment Q1: A). Do the cutover T-18.5, deploy, and run smoke. Record the printed commit, exit codes and `config --services` (REQ-01, 02, 05, 11).
2. Run TC-54, TC-55, TC-51 with seeded orders, TC-60 on a copy of the volume, and TC-61. Run TC-26 and TC-39 locally (REQ-06, 07, 12, 13, 14, 18, 19).
3. Run `SHOPLITE_E2E=1 npm run test:deploy`, and make sure that TC-45 ran (REQ-03, 04, 08, 09, 15, 19, 20, 21). Read the TC-62 error: it must name the certificate (D-15). Do the `proxy` part of TC-65 by hand: the E2E test does not have it (D-17).
4. Deploy `628dc9f` again (TC-46 stops the project). From another host, run TC-56 part 2. From 2 hosts, run TC-85. A skip is not a pass.
5. Give the records to QE and run QE again. Then do the demo scenarios as a person, or first decide demo Q1: B for an agent. Demo Q1: C accepts the gaps instead, with a named owner.

### Round 6 (demo f93c01d)
| Finding | Tasks | Cause |
|---|---|---|
| F-06 | needs a person. No task | Same cause as round 5: 18 REQ have no demo proof on `628dc9f`. The demo saw no app defect and says to create no code task. Nobody has recorded the round 5 runs |

- Do the round 5 steps (demo Q1: A). `628dc9f` is deployed and `gitleaks` is installed, but the cutover T-18.5 is still pending. No host file exists, so TC-55 needs a person to make one. Do not start another rework round or demo run before these records exist. It gives the same REWORK. If nobody can do the runs, decide demo Q1: B or C.
