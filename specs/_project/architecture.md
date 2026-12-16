---
artifact: project-architecture
pbi: _project
status: approved
harness_version: 1.16.2
template_version: 1.1.0
upstream:
  brief.md: 87582c04d29528ec80f7a7cae7032600be699df7
decisions:
  Q1: A (default)
template: project-architecture
section_lines:
  Scenarios view: 20
  Logical view: 20
  Development view: 15
  Process view: 20
  Physical view: 60
  Decisions: 20
  Threats: 25
  Quality answers: 15
  Open questions: 60
no_na:
  - Summary
  - Scenarios view
  - Physical view
  - Threats
---

# Project architecture: ShopLite

The 4+1 views of the whole project. A PBI plan records only what differs. ADRs are in `adr/` (this folder). The SA is the only role that writes them.

## Summary
ShopLite is one Node.js web application with one SQLite file, behind a Caddy proxy.
Rootless Podman runs it with `podman compose` on one host, in one environment named `demo` (ADR-01, ADR-02).
The Foundation PBI is P-04 in the brief. It builds the deploy command and the smoke test.

## Scenarios view
These scenarios drive the design. The brief has goals (G-01 to G-03) and PBIs (P-01 to P-04). Requirement IDs (REQ-nn) come later, from the PO of each PBI.

| ID | Scenario | Drives |
|---|---|---|
| SC-01 | A viewer goes from the product list to a paid order in 3 minutes or less (G-01, P-01 to P-03) | One app, one SQLite file, one transaction for stock and order |
| SC-02 | A shopper places an order while another shopper buys the last item (P-01) | Reduce stock and create the order in one transaction |
| SC-03 | A shopper pays twice by a repeated request (P-02) | The server sets the payment state once |
| SC-04 | A shopper opens an order with no sign-in (P-03) | A random order reference, no cache, no referrer |
| SC-05 | A person deploys the merged code and checks it (P-04, G-03) | Podman Compose, deploy command, smoke test, no paid service |
| SC-06 | Old orders must go after 30 days (P-01) | Cleanup job. Backups hold no orders |

![Scenarios view](diagrams/sa-scenarios.svg)

## Logical view
The system keeps the existing catalog and cart (issues #1 and #2) and adds new areas as modules of the same app.

| Container | Responsibility | Technology |
|---|---|---|
| browser | Shows pages. Keeps the cart in `localStorage` | HTML, CSS, small ES modules |
| proxy | TLS, HTTP to HTTPS redirect, HSTS, rate limit | Caddy (exists in `src/proxy/`) |
| app | Catalog, cart, checkout, simulated payment, order view, order cleanup | Node.js 22, Express 4 |
| data volume | Products, stock and orders | SQLite file, `better-sqlite3` |
| backup | One copy of the database each day, with no order rows | Same image as `app` |

Request path: browser, proxy, app, SQLite file.

![Logical view](diagrams/sa-logical.svg)

## Development view
- Specs repo: `brief.md`, this file, the ADRs and one folder for each PBI.
- Code repo: one Node.js package. One folder in `src/` for each area (`catalog`, `cart`, and later `checkout`, `orders`).
- Shared code: `src/db`, `src/config.js`, `src/errors.js`, `src/public`.
- Deploy files: `src/deploy/`, because the Developer role can write `src/**`.
- Configuration: environment variables only. `src/config.js` checks them at start.
- Tests: unit tests with `node --test`, and Cucumber features. Commands are in `harness-overrides.yaml`.

![Development view](diagrams/sa-development.svg)

## Process view
- One `app` instance. Express handles requests in one Node.js process.
- `better-sqlite3` is synchronous. Writes are short, so one writer is enough for 50 requests/s.
- Place order: one transaction reduces stock and creates the order.
- Pay: the server sets the payment state once. A repeated request does not pay twice.
- Cleanup: `app` deletes orders older than 30 days at start and then each day.
- Backup: `backup` copies the database each day with the SQLite backup function and removes order rows.
- The proxy limits each client address. No component calls an external system at run time.

![Process view](diagrams/sa-process.svg)

## Physical view
The deployment model. Every PBI follows it.

- Environments: `local` (developer runs `npm start` and `npm test`, no deploy). `demo` (the only deployed environment. It serves the demo and the release).
- Hosting: one Linux host that the team has, with rootless Podman 4.9 or later, a Compose provider for `podman compose`, Node.js 22 and `curl`. The MVP needs no root right and no Docker Engine.
- The Compose project is `shoplite`. Only `proxy` publishes ports: 1 HTTP port and 1 HTTPS port. The defaults are 8080 and 8443, because rootless Podman cannot publish a port below 1024 and other services often hold 80 and 443. The host file can set other ports from 1024 up.
- Each service has `restart: unless-stopped`. `app` has a health check on `GET /health`.
- Known MVP limit: the services do not start again after a host reboot or after the last logout of the user. That needs user linger and a systemd user unit, which a person sets up later.
- How to deploy: the DevOps step runs `commands.deploy`, then `commands.smoke`, from the root of the code repo on the merged default branch. A person adds this block to `harness-overrides.yaml` of the code repo:

```yaml
commands:
  deploy:
    - sh src/deploy/deploy.sh
  smoke:
    - node src/deploy/smoke.js
```

- Foundation PBI (P-04) must deliver, in `src/deploy/`: `compose.yaml`, `app.Dockerfile` (with its `.dockerignore`), `deploy.sh`, `smoke.js`, `backup.js`. The proxy builds from `src/proxy/Dockerfile`.
- `deploy.sh`: stops at the first error. Reads the host file if it exists. Starts the user unit `podman.socket` and runs `podman compose up -d --build --wait`. Tags images with the commit. Runs the seed job with `--if-empty`, so existing data stays.
- Podman rule 1: give the Compose client an empty `DOCKER_CONFIG`. If not, it sends a stored Docker Hub login to Podman and the image pull can fail.
- Podman rule 2: a health check command in `compose.yaml` has no space inside one argument. The Docker API of Podman 4.9 splits it on spaces.
- Podman rule 3: tests read published ports with `podman port`. The command `compose ps` does not show them all.
- `smoke.js`: exits with an error if one check fails. Uses only Node.js built-in modules. Checks `/health`, a product list with 1 or more products, the cart page and the HTTP to HTTPS redirect. It accepts an untrusted certificate only for the host name `localhost`.
- P-04 also delivers one thin page that is deployed and loads. Each later PBI adds one read-only smoke check for each new page that needs no existing order.
- Rollback: a person checks out the previous good commit and runs the deploy command again.
- Configuration: the app reads environment variables. A developer adds the default in `config.js` and the variable in `compose.yaml` as `${NAME:-default}`. A value that differs on the host goes in `~/.config/shoplite/demo.env`. A person sets it.
- Secrets: ShopLite has none now. A later secret is a file in `~/.config/shoplite/secrets/` on the host. A person creates it. `compose.yaml` mounts it as a Compose secret. No secret value is in a repo, an image or a log.
- Provisioning: a developer declares a new service or volume in `compose.yaml`. The deploy command creates it. A resource outside Compose (host, DNS name, firewall rule) needs a person. A paid service is not permitted (G-03).
- Deployment requests: the developer writes one row `ID | Kind | Name | Environments | Purpose` in the dev notes. Kind is `config` (variable name), `secret` (name, never the value), `resource` (service, volume or outside resource) or `migration`. Environments is `demo`.
- The agents create no real resource and no secret. The DevOps step marks Compose items `done` after deploy and all other items `pending-person`.

![Physical view](diagrams/sa-physical.svg)

## Decisions
| ID | Decision | Record |
|---|---|---|
| D-01 | Run all containers with rootless Podman and Compose on one existing host | [ADR-01](adr/ADR-01.md) |
| D-02 | Keep one application and one SQLite file, also for orders and payment | [ADR-02](adr/ADR-02.md) |
| D-03 | Simulate payment inside `app`. The brief permits no provider (brief Q4) | N/A: set by the brief |
| D-04 | Publish only the proxy ports, so a client cannot bypass the proxy | [ADR-01](adr/ADR-01.md) |
| D-05 | Remove order rows from each backup copy, so no order lives more than 30 days | [ADR-02](adr/ADR-02.md) |
| D-06 | Put deploy files in `src/deploy/`, so the Developer role can write them | [ADR-01](adr/ADR-01.md) |
| D-07 | Use one deployed environment, `demo`, and no `staging`. Made-up data has a low cost of failure | N/A: easy to change later |
| D-08 | Foundation is P-04, and P-01 depends on it. The deploy base comes first | N/A: set by the brief |

## Threats
STRIDE threats of the whole system. ASVS level 1, version 5.0.0.

| ID | Threat | STRIDE | Control | ASVS |
|---|---|---|---|---|
| TH-01 | SQL injection through any input | Tampering | Bound SQL parameters. Validate all input on the server | v5.0.0-1.2.4 |
| TH-02 | Stored XSS through a name or delivery detail in a page | Tampering | Escape all HTML output | v5.0.0-1.2.1 |
| TH-03 | A shopper changes a price, total, stock or payment state | Tampering | The server computes all values. It ignores client values | v5.0.0-2.2.1 |
| TH-04 | A repeated request pays or orders twice | Tampering | One transaction. The server sets the payment state once | v5.0.0-2.3.1 |
| TH-05 | A person guesses an order address and reads an order | Information disclosure | Random order reference of 128 bits or more. Never a row number | v5.0.0-11.5.1 |
| TH-06 | An order page is cached or the reference leaks in a referrer | Information disclosure | `Cache-Control: no-store` and `Referrer-Policy: no-referrer` | v5.0.0-14.3.2 |
| TH-07 | A network attacker reads or changes traffic | Tampering | TLS at the proxy. The app port is not published | v5.0.0-12.2.1 |
| TH-08 | A fake site or a downgrade to HTTP | Spoofing | HTTP to HTTPS redirect and HSTS | v5.0.0-3.4.1 |
| TH-09 | Many requests overload the one host | Denial of service | Rate limit in the proxy. Bound input sizes | v5.0.0-2.4.1 |
| TH-10 | A stack trace or internal field in an answer | Information disclosure | One error handler with a generic message | v5.0.0-16.5.1 |
| TH-11 | A viewer types real personal data. Logs or backups keep it | Information disclosure | Notice at checkout. No delivery data in logs. No orders in backups. Delete after 30 days | v5.0.0-14.2.1 |
| TH-12 | A client denies an order or payment | Repudiation | The app logs order and payment events with a time and an internal ID, with no personal data | v5.0.0-16.2.5 |
| TH-13 | A known flaw in a dependency | Elevation of privilege | `npm audit` in CI. Update high and critical findings in 30 days | v5.0.0-15.2.1 |
| TH-14 | A write route changes data with no check | Elevation of privilege | Allow only the routes of the design. Other methods give 405 | v5.0.0-8.2.1 |
| TH-15 | A person with host access reads a secret or the data file | Information disclosure | Secrets in files outside the repos with owner-only rights. Mounted as Compose secrets | v5.0.0-13.3.1 |

## Quality answers
| Quality target (from the brief) | How the architecture meets it |
|---|---|
| Availability 99.0% each month on one host | Restart policy and health check. No evidence yet: see the Open questions |
| Performance p95 500 ms or less at 50 requests/s, 10,000 products | Indexed SQLite queries and the existing catalog cache. A load test in P-04 or P-01 must confirm it |
| Security OWASP ASVS 5.0 level 1 | Threats TH-01 to TH-15. TLS and rate limit in the proxy |
| Data protection: made-up data, delete orders after 30 days | Notice at checkout, cleanup job, backups with no orders |
| Compatibility: latest 2 versions of Chrome, Edge, Firefox and Safari | Server HTML with small ES modules. No front-end framework |
| Complete by 2027-03-31 with no paid services (G-03) | One existing host. Open source tools only |

## Open questions
### Q1. Which host runs `demo`, and who can reach it?
Why it matters: It sets the certificate, the host work and who can see the demo.

| Option | Result | Cost |
|---|---|---|
| A. The host that runs the DevOps step, at `https://localhost` | No new host, DNS name or access key | Only a person on that host sees the demo. The browser warns about the certificate |
| B. The same host with a public DNS name | Viewers use their own devices with a trusted certificate | A DNS name, open ports 80 and 443, and public exposure |
| C. A separate server, with Docker over SSH | The demo does not depend on the runner host | A server, an SSH key and changes to the commands |

Default used: A
Why the default: It needs no resource that the team has not confirmed.
Reviewer action: choose A, B or C
