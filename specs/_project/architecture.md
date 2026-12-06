---
artifact: project-architecture
pbi: _project
status: approved
harness_version: 1.15.0
template_version: 1.1.0
upstream:
  brief.md: 9ea3d4f19354d36ef49f842459fffe9f2b84d76c
decisions:
  Q1: A (default)
template: project-architecture
section_lines:
  Deployment model: 60
  Containers: 30
no_na:
  - Summary
  - Context
  - Containers
  - Deployment model
  - Decisions
---

# Project architecture: ShopLite

## Summary
ShopLite is one Node.js web application with one SQLite file, behind a Caddy proxy.
Docker Compose runs it on one host, in one environment with the name `demo` (ADR-01, ADR-02).

## Context
| Actor or system | Relation to ShopLite |
|---|---|
| Guest shopper or demo viewer | Uses the web pages over HTTPS, without sign-in, on screens 360 px wide or more |
| Operator (a person) | Prepares the host, sets host values and restores a backup |
| DevOps step | Runs the deploy and smoke commands on the host |
| External systems | None at run time. Payment is simulated inside ShopLite |

| Quality | Target from the brief | Architecture answer |
|---|---|---|
| Availability | 99.0% each month on one host | Restart policy and health checks |
| Performance | p95 500 ms or less at 50 requests/s, 10,000 products | Indexed SQLite queries and the existing catalog cache |
| Security | OWASP ASVS 5.0 level 1 | TLS and rate limit in the proxy. The app port is not published |
| Data protection | Made-up data only. Delete orders after 30 days | Cleanup job in the app. Backups hold no orders |
| Compatibility | Latest 2 versions of Chrome, Edge, Firefox and Safari | Server HTML with small scripts, no front-end framework |

## Containers
| Container | Responsibility | Technology |
|---|---|---|
| browser | Shows the pages and keeps the cart in `localStorage` | HTML, CSS, small ES modules |
| proxy | TLS, HTTP to HTTPS redirect, HSTS, rate limit | Caddy with the rate limit plugin |
| app | Catalog, cart, checkout, simulated payment, order view, order cleanup | Node.js 22, Express 4, one module for each area |
| backup | Makes one copy of the database each day, without order rows | Same image as `app` |
| data volume | Products, stock and orders | One SQLite file, WAL mode, `better-sqlite3` |

Request path: browser, then `proxy`, then `app`, then the SQLite file.

## Deployment model
Every PBI follows this. A PBI solution records only what differs.

- Environments:
  - `local`: a developer runs `npm start` and `npm test`. It has no deploy.
  - `demo`: the only deployed environment. It serves the demo and the release (D-07).
- Hosting:
  - One Linux host that the team already has, with Docker Engine, Compose, Node.js 22 and `curl` (Q1).
  - The DevOps step runs on this host. Docker starts at host boot.
  - The default address is `https://localhost`, with a local Caddy certificate (Q1).
  - The Compose project name is `shoplite`. Only `proxy` publishes ports (80 and 443).
  - Each service has `restart: unless-stopped`. `app` has a health check on `GET /health`.
- Files: P-01 adds these files in `src/deploy/`, because the Developer role can write `src/**`.
  - `compose.yaml`, `app.Dockerfile`, `app.Dockerfile.dockerignore`, `deploy.sh`, `smoke.js`, `backup.js`.
  - `proxy` builds from the existing `src/proxy/Dockerfile`.
- How to deploy:
  - The DevOps step runs the commands from the root of the code repo, on the merged default branch.
  - A person adds this block to `harness-overrides.yaml` in the code repo before the first deploy:

```yaml
commands:
  deploy:
    - sh src/deploy/deploy.sh
  smoke:
    - node src/deploy/smoke.js
```

  - `deploy.sh` stops at the first error. It reads the host file, if the file exists.
  - It runs `docker compose up -d --build --wait` and tags the images with the commit.
  - It then runs the seed job in `app` with `--if-empty`. P-01 adds this option. Existing data stays.
  - `smoke.js` exits with an error if one check fails. It uses only Node.js built-in modules.
  - Smoke checks: `/health`, a product list with 1 or more products, the cart page, the HTTPS redirect.
  - `smoke.js` accepts an untrusted certificate only when the host name is `localhost`.
  - A PBI adds one read-only smoke check for each new page that needs no existing order.
  - Rollback: a person checks out the previous good commit and runs the deploy command again.
- Configuration:
  - The app reads environment variables only. `src/config.js` checks them at start.
  - A developer adds the default in `config.js` and the variable in `compose.yaml` as `${NAME:-default}`.
  - A value that differs on the host goes in `~/.config/shoplite/demo.env`. A person sets it.
- Secrets:
  - ShopLite has no secret now.
  - A later secret is a file in `~/.config/shoplite/secrets/` on the host. A person creates it.
  - `compose.yaml` mounts it as a Compose secret. No secret value is in a repo, an image or a log.
- Provisioning:
  - A developer declares a new service or volume in `compose.yaml`. The deploy command creates it.
  - A resource outside Compose (host, DNS name, firewall rule) needs a person.
  - A paid service is not permitted (brief G-03).
- Data changes: `app` changes the schema at start. Each change is additive and safe to run again.
- Deployment requests: one row `ID | Kind | Name | Environments | Purpose` for each need. Environments is `demo`.

| Kind | Name to write | What the DevOps step does |
|---|---|---|
| `config` | The variable name. Give the default in Purpose | `done` if `compose.yaml` has the value, else `pending-person` |
| `secret` | The secret name, never the value | `pending-person` until a person creates the file |
| `resource` | The Compose service or volume, or the outside resource | `done` after deploy for Compose, else `pending-person` |
| `migration` | The schema or data change | `done` if the deploy applies it, else `pending-person` |

## Cross-cutting concerns
- Security: validate all input on the server. Use bound SQL parameters and escape all HTML output.
- Security: prices, totals, stock and payment state come only from the server.
- Order access: the order address holds a random reference of 128 bits or more, never a row number.
- Order pages: send `Cache-Control: no-store` and `Referrer-Policy: no-referrer`.
- Write routes: reduce stock and create the order in one transaction. A repeated request must not pay twice.
- Logs: write to standard output. Docker rotates them. Do not log delivery details or order references.
- Errors: use the one Express error handler. Show a generic message with no stack trace.
- Data: `app` deletes orders older than 30 days at start and then each day.
- Backup: `backup` keeps 7 daily copies on the host, with all order rows removed (D-05).
- Scale: run 1 `app` instance only, because of SQLite and the in-process cache.

## Decisions
| ID | Decision | Why | Record |
|---|---|---|---|
| D-01 | Run all containers with Docker Compose on one existing host | Repeatable deploy with no paid service | [ADR-01](adr/ADR-01.md) |
| D-02 | Keep one application and one SQLite file, also for orders and payment | Keeps catalog and cart. One transaction covers stock and order | [ADR-02](adr/ADR-02.md) |
| D-03 | Simulate payment inside `app` | The brief permits no provider (Q4 of the brief) | N/A: set by the brief |
| D-04 | Publish only the proxy ports | A client cannot bypass the proxy controls (PBI #1 defect D-03) | [ADR-01](adr/ADR-01.md) |
| D-05 | Remove order rows from each backup copy | A backup must not keep orders longer than 30 days | [ADR-02](adr/ADR-02.md) |
| D-06 | Put deploy files in `src/deploy/` | The Developer role can write them with no harness change | [ADR-01](adr/ADR-01.md) |
| D-07 | Use one deployed environment, `demo`, and no `staging` | The brief sets one host. A sample with made-up data has a low cost of failure | N/A: easy to change later |

## Risks
- One host is one point of failure. A host failure or a long stop can break the 99.0% target.
- No monitoring measures availability. The project has no evidence for the target without it.
- A deploy stops the app for some seconds.
- With no `staging`, a bad deploy shows in the demo until rollback.
- The backups are on the same host. A disk failure loses the data and the copies.
- A restore loses all orders.
- Rootless Docker or a load balancer can hide client addresses. All clients then share 1 rate limit.
- Nobody has built the proxy image in a deploy flow. The image build needs network access.
- Until a person adds the `commands` block and P-01 adds the files, no PBI can deploy.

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
