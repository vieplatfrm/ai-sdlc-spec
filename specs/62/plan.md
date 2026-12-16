---
artifact: plan
pbi: 62
status: approved
harness_version: 1.23.0
template_version: 1.1.0
upstream:
  requirements.md: aa5071445184e35c50d66658637ad79fad868ea1
  project:architecture.md: 1df60e723a2ec31a71aae32dfc6600cf3b1c2193
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: B
  Q4: A (default)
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
Add the Compose project `shoplite`, the deploy and smoke commands, the daily backup and the thin page `/foundation` in 15 tasks. T-01 to T-14 are merged.
REQ-08 now permits moved proxy ports, so F-01 needs no change to the runtime code.
The only new task is T-15: a REQ-08 check that a person can run from another host. The critical path is T-15 (1 PR).

## Design
- Use the Physical view as it is: one host, environment `demo`, Compose project `shoplite`, files in `src/deploy/` (ADR-01, D-06).
- Reuse the code that exists: `GET /health` in `src/app.js` (REQ-10), the proxy in `src/proxy/` (REQ-08), the seed job in `src/db/seed.js` (REQ-06).
- The code repo already has the `commands` block in `harness-overrides.yaml`. This PBI adds only the files that it calls.
- Add the thin page `GET /foundation` as a new area `src/foundation/` (requirements Q1 default A, REQ-16, REQ-17).
- Add the flag `--if-empty` to the seed job. It ends with code 0 and changes nothing when the catalog has data (REQ-06).
- `app` and `backup` are only on an internal Compose network with no route out of the host. `proxy` is also on the published network (REQ-08, REQ-21, H-01).
- The app image is `node:22-bookworm-slim`, pinned to a patch version, and runs as the user `node` (REQ-20, H-02).
- `backup` uses the app image with the command `node src/deploy/backup.js` (Logical view).
- `smoke.js` holds a list of named check functions. A new check is one function in the list (Maintainability).

Differences from the project architecture:
- The ignore file of the app image is `src/deploy/app.Dockerfile.dockerignore`, not `.dockerignore`. The build context is the repo root, so Docker reads only that name (Q1).
- `deploy.sh` stops when the work tree has changes that are not committed, so the commit tag is true (Q2, REQ-05).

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
| `src/deploy/deploy.sh` | new | `sh src/deploy/deploy.sh`. Exit 0 or not 0. Prints `commit <id>` |
| `src/deploy/smoke.js` | new | `node src/deploy/smoke.js`. Env `SMOKE_BASE_URL` (default `https://localhost`). Prints `PASS <name>` or `FAIL <name>: <reason>` |

Compose details:
- `proxy`: ports `${HTTP_PORT:-80}:80` and `${HTTPS_PORT:-443}:${HTTPS_PORT:-443}`, `PUBLIC_HTTPS_PORT=${HTTPS_PORT:-443}`, `APP_UPSTREAM=app:3000`, `SITE_ADDRESS=${SITE_ADDRESS:-localhost}`, volume `caddy_data`. Networks `edge` and `backend`.
- `app`: no `ports`. `DB_PATH=/data/catalog.db`. Health check with `node -e` and `fetch` on `http://127.0.0.1:3000/health`, interval 5 s, timeout 1 s, retries 3, start period 10 s. Network `backend` only.
- `backup`: volumes `data` and `backups`. Network `backend` only.
- All services: `restart: unless-stopped`, log driver `json-file` with `max-size: 10m` and `max-file: 3`.
- Network `backend` has `internal: true`. It has no route out of the host.

![Components](diagrams/tl-components.svg)

## Data
No table changes and no migration. The schema stays as `src/db/schema.sql` and `src/db/open.js` define it.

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
4. `docker compose -p shoplite -f src/deploy/compose.yaml build`. A failed build stops the script before any service starts (REQ-03).
5. `docker compose ... up -d --wait --wait-timeout 120`. If `app` is not healthy at 120 s, Compose exits with an error and the script stops (REQ-04).
6. `docker compose ... exec -T app node src/db/seed.js --if-empty`. Existing products stay (REQ-06).
7. Print `deployed <id>` and exit 0 (REQ-02).

Smoke (`node src/deploy/smoke.js`) (REQ-11 to REQ-15):
1. Run the checks in order. Each request has a timeout of 5 s. The full run has a limit of 30 s.
2. `health`: `GET /health` is 200 with `status` `ok`. `products`: `GET /api/products` has 1 or more items.
3. `cart page`: `GET /cart` is 200. `redirect`: `GET http://<host>:<HTTP port>/` is 301 or 308 to `https://<host>:<HTTPS port>/`. The ports come from the environment, then the host file, then 80 and 443.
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

Restart (REQ-09): Docker starts an exited process again by `restart: unless-stopped`. `docker compose stop` is the only stop that it keeps.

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
| Functional suitability | 21 of 21 REQ pass. 0 failed smoke checks after each deploy | Each REQ is in a task with a test. T-08 runs deploy and then smoke |
| Performance efficiency | Deploy 10 min or less. Smoke 30 s or less. Thin page p95 500 ms at 50 requests/s | Slim base image and `npm ci` cache layer. Smoke limit 30 s. Thin page is static HTML. Load test in P-01 (requirements Q2) |
| Compatibility | Latest 2 versions of 4 browsers, 360 px | Plain HTML with the existing `styles.css` and a viewport tag. No script |
| Interaction capability | 2 commands. Failed check names. No scroll at 360 px | `deploy.sh` and `smoke.js`. One `FAIL <name>` line for each check |
| Reliability | 99.0% each month. App back in 60 s or less | `restart: unless-stopped`, health check, `--wait`, log rotation |
| Security | ASVS L1, HTTPS redirect, only the 2 ports of `proxy` open, 0 secrets | TH-16 to TH-24. No secret in the design. Internal network for `app` |
| Maintainability | 1 function for each new check. 0 packages in `smoke.js` | Check list in `smoke.js`. Built-in modules `node:https` and `node:http` only |
| Flexibility | Rollback is 1 deploy, 10 min or less | Data in a named volume. Seed with `--if-empty`. Images tagged with the commit |
| Safety | N/A: sample shop with made-up data | N/A: no safety risk |

## ADR requests
| Handoff | Decision needed | Why an ADR |
|---|---|---|
| H-01 | Block run-time network access out of the host for `app` and `backup` with an internal Compose network | P-01 to P-03 meet it again. An outside call later needs a new network rule |
| H-02 | Choose the app base image: `node:22-bookworm-slim` or `node:22-alpine` | Native modules like `better-sqlite3` and each later dependency depend on it |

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

Size: S = 1 or 2 commits, M = 3 or 4 commits. Each commit has 300 changed lines or fewer and 10 files or fewer.

## Order
1. T-01, T-02, T-03 and T-04 in parallel
2. T-05 (after T-03 and T-04) and T-07 (after T-01)
3. T-06 (after T-02 and T-05)
4. T-08 (after T-06 and T-07)
5. Rework round 1: T-09 and T-10 in parallel
6. T-11 (after T-09 and T-10). Then do the person steps in Rework, deploy and run the demo
7. Rework round 2: T-12. Then do the person steps in Round 2, deploy and run the demo
8. Rework round 3: T-13, then T-14 (both change `e2e.test.js`). Then do the person steps in Round 3 and run the demo
9. After the REQ-08 change: T-15. Then a person runs its check from another host. QE, DevOps and the demo run again on the new requirements

## Definition of Done
- [ ] Code and tests merged into `develop` through one PR.
- [ ] Every linked scenario passes. A scenario of a REQ in many tasks passes when the last of these tasks merges.
- [ ] Lint and analyzers pass.
- [ ] Commits follow Conventional Commits and have a `Refs:` footer.
- [ ] Each commit has 300 changed lines or fewer and 10 files or fewer.
- [ ] `npm audit` shows 0 high or critical findings.
- [ ] Each threat control of the task (TH-16 to TH-24) has a test.
- [ ] Docker-gated tests skip with a clear message when Docker is not there, and pass on the `demo` host.
- [ ] T-08: one deploy and one smoke run on the `demo` host end with code 0.
- [ ] T-11: `SHOPLITE_E2E=1 npm run test:deploy` passes on the `demo` host with the moved ports.
- [ ] T-12: after the deploy on the `demo` host, the smoke command prints 5 `PASS` lines and exits 0.
- [ ] T-13, T-14: TC-64 and TC-66 run and pass on the `demo` host with `SHOPLITE_E2E=1`. A skip is not a pass. T-15: its check passes from another host against the `demo` ports.

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| The CI runner has no Docker or no network for image builds | T-06 and T-08 tests do not run in CI | Gate the tests on Docker. Run them on the `demo` host. Record the result in the dev notes |
| `better-sqlite3` needs a build tool when no prebuilt binary matches | The image build fails | Build stage has `python3`, `make` and `g++`. The run stage does not |
| The WAL files need write access for a read-only connection | The backup fails | Mount `data` read-write in `backup`. Open the source with `readonly: true` |
| Caddy tries to install its local root in a trust store | Log noise or an outgoing call | Check the `proxy` log in T-08. Add `skip_install_trust` to the Caddyfile if necessary |
| A volume from an earlier run has files owned by `root` | `app` cannot write `catalog.db` | T-03 sets `/data` owner. T-08 tests a deploy on a clean host and a second deploy |
| The `example.org` check needs a name that points to the host | REQ-15 test is wrong | Use the `servername` and `lookup` options of `node:https` to send `example.org` to `127.0.0.1` |
| A public host name with moved ports gets no trusted certificate | Browsers reject the site | Move the ports only with `localhost`. Keep 80 and 443 for a public name |
| The host firewall blocks the moved ports, or drops port 3000 with no answer | The T-15 check fails from another host | A person opens the 2 ports. The output names the port and the error code, so the person can see the cause |
| The SA chooses another option in H-01 or H-02 | T-03 and T-05 change | Both are 1 file each. Start T-03 and T-05 after the ADRs merge if possible |
| The deploy step starts before a person writes `demo.env` | `proxy` tries 80 and 443, which another container holds | Do the Round 2 person steps before the deploy step starts |
| TC-66 samples TCP sockets each 0.5 s or slower | It can miss a very short connection or UDP traffic | Take a sample after smoke ends, when closed sockets are often in `TIME_WAIT`. The demo states this limit |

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

## Rework

### Round 1 (demo 9394c77)
| Finding | Tasks | Cause |
|---|---|---|
| F-01 | T-09, T-10, T-11 | Another container (`ecommerce-control-plane`) holds host ports 80 and 443. `compose.yaml` fixes `proxy` to these ports |

- `backup` did not run for the same cause: the failed start of `proxy` stopped `docker compose up`. It needs no task of its own.
- The 404 answers came from the other service. `smoke.js` and `e2e.test.js` also assume ports 80 and 443.

Design change. It replaces the `proxy` ports in Compose details:
- Ports: `${HTTP_PORT:-80}:80` and `${HTTPS_PORT:-443}:${HTTPS_PORT:-443}`.
- `compose.yaml` passes `PUBLIC_HTTPS_PORT` to `proxy`, with the value `${HTTPS_PORT:-443}`.
- Do not pass `HTTPS_PORT` to `proxy`: the Caddyfile already uses that name for `https_port`.
- The Caddy site address gets the suffix `:{$PUBLIC_HTTPS_PORT:443}`, so that the HTTP redirect names the public port.
- This redirect behaviour is not proven. The proxy test of T-09 sets a public port that differs from `https_port` and checks `Location`.
- The proxy test that exists must set `PUBLIC_HTTPS_PORT` to its HTTPS port.
- `smoke.js` reads each port from the environment, then from `~/.config/shoplite/demo.env`, then uses 80 or 443. It uses built-in modules only (REQ-14).
- `SMOKE_BASE_URL` still replaces the HTTPS address. The redirect check always uses the HTTP port.
- In `e2e.test.js`, the health request uses the `get` function of `smoke.js`, because `fetch` rejects the local certificate.

A person does this on the `demo` host before the next deploy:
1. Check that ports 8080 and 8443 are free. If they are not, select 2 other free ports. Do not use 3000.
2. Write `HTTP_PORT=8080` and `HTTPS_PORT=8443` in `~/.config/shoplite/demo.env`.
3. Install `gitleaks`, so that TC-64 scans for secrets (deployment request T-08.1).

After the deploy, the thin page is at `https://localhost:8443/foundation`.

### Round 2 (demo f9aa695)
| Finding | Tasks | Cause |
|---|---|---|
| F-01 | T-12, and the person steps below | `~/.config/shoplite/demo.env` did not set the 2 ports, so `proxy` used port 80. After that, D-01 makes the `products` check fail |

- The port conflict needs no new code. T-09 to T-11 are merged, but the person steps of round 1 were not done.
- `proxy` and `backup` stayed in state `Created` for the same cause. The 404 answers did not come from ShopLite.
- D-01 is a code bug: `smoke.js` reads `items`, but the API returns `products`. T-12 fixes it.
- D-02 to D-09 of the quality report get no task in this round (Q3, Q4).

A person does this on the `demo` host. Do steps 1 to 4 before the next deploy step starts:
1. Check that ports 8080 and 8443 are free. If they are not, select 2 other free ports. Do not use 3000.
2. Write `HTTP_PORT=8080` and `HTTPS_PORT=8443` in `~/.config/shoplite/demo.env` of the user who runs the deploy.
3. Install `gitleaks` (deployment request T-08.1).
4. Decide Q3. With moved ports, REQ-08 is not true word for word, so the demo can fail it.
5. Before `SHOPLITE_E2E=1 npm run test:deploy`, run `sudo -v` (deployment request T-11.1).
6. These tests stop the `shoplite` project (TC-46). Run the deploy again after them, before the demo.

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
