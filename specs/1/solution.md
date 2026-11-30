---
artifact: solution-4plus1
pbi: 1
status: approved
harness_version: 1.4.2
template_version: 1.1.0
upstream:
  requirements.md: b6cc9e19a2971175a297d6b0be9153665c357561
decisions:
  Q1: A (default)
  Q2: A (default)
template: solution-4plus1
section_lines:
  Scenarios view: 20
  Logical view: 15
  Development view: 15
  Process view: 15
  Physical view: 15
  Decisions: 15
  Threats: 25
  Quality answers: 15
  Open questions: 80
no_na:
- Summary
- Scenarios view
- Threats
---
# Solution: Product catalog

## Summary
Add a read-only catalog module to the ShopLite Express app. It serves HTML pages and a JSON API from one catalog service (ADR-03).
Data is in one SQLite file (ADR-01). Results are cached 60 s in the process and 60 s in the browser, so data is 120 s old or less (ADR-02, H-01).
Paging uses page numbers with a configurable page size (ADR-04).

## Scenarios view
| Use case | REQ-nn | Design element |
|---|---|---|
| UC-1 List products | REQ-01..REQ-06, REQ-08, REQ-16 | `GET /products?page=n`, `GET /api/products?page=n`. Sort `name, id`. Size `PAGE_SIZE` (ADR-04) |
| UC-2 Open one product | REQ-07, REQ-08, REQ-09, REQ-16 | `GET /products/:id`, `GET /api/products/:id`. Unknown or bad ID: 404 "Product not found" |
| UC-3 Filter by one category | REQ-10..REQ-15 | `?category=<slug>` on the list routes. `GET /api/categories` gives only categories with 1 or more products |
| UC-4 Change product data | REQ-17, BR-06 | The seed job writes SQLite. Cache 60 s + browser 60 s = 120 s or less (ADR-02) |

Rules that the service applies:
- A page out of range or not a whole number gives 404 "Page not found" (REQ-05). Page 1 is always valid.
- 0 products: "No products yet" (REQ-06). Unknown or empty category: status 200, empty list, "No products in this category" (REQ-15).
- No image: the page shows `/static/placeholder.svg` (REQ-08). Price: `price_minor` / 100 with 2 decimals, then the currency code: "9.50 EUR" (REQ-16).
- "Clear filter" is a link to `/products` with no query, so it opens page 1 (REQ-14).

![Scenarios view](diagrams/sa-scenarios.svg)

## Logical view
- **Web pages router**: HTML for the list, the filtered list and the details page. Views escape every value (ADR-03).
- **JSON API router**: the same data as JSON. Only GET and HEAD. Other methods give 405.
- **Catalog service**: checks input, applies the paging rules (ADR-04) and the messages, and formats the price (REQ-16).
- **Result cache**: TTL 60 s, LRU with 1000 keys, wraps the repository calls (ADR-02).
- **Catalog repository**: the only module with SQL. Bound parameters only (ADR-01).
- **Config**: `PAGE_SIZE`, `CACHE_TTL_S`, `HTTP_MAX_AGE_S`, `DB_PATH` from environment variables. Checked at start.
- The service returns data objects with only the shown fields: id, name, price, description, categories, image (TH-06).

![Logical view](diagrams/sa-logical.svg)

## Development view
Code read: `src/app.js` (`createApp()`, `express.json()`, `GET /health`), `src/server.js` (`PORT`),
`tests/features/health.feature`, `tests/steps/http.steps.js` (supertest), `cucumber.js`, `eslint.config.js` (CommonJS), `package.json` (Express 4, Node 22 or later).
There is no data store and no catalog code. Reuse:
- Keep `createApp()`. Change it to `createApp(deps)`, so tests inject a repository on SQLite `:memory:`.
- Keep the Cucumber + supertest pattern. Add `tests/features/catalog/*.feature` with the `@REQ-nn` tags from requirements.md.
- Keep CommonJS, ESLint and Prettier. Add `better-sqlite3` and the dev tool `c8` for line coverage.
New: `src/config.js`, `src/catalog/` (routers, service, cache, repository, price, views), `db/schema.sql`, `db/seed.js`, `public/`.

![Development view](diagrams/sa-development.svg)

## Process view
- One Node process handles all requests. `better-sqlite3` is synchronous. Each indexed query takes a few milliseconds.
- A request: router, service, cache. On a miss: repository, SQLite, then the cache stores the result for 60 s.
- Each catalog response has `Cache-Control: public, max-age=60` (ADR-02).
- The seed job is a separate process. SQLite WAL mode lets it write while the app reads.
- An unexpected error goes to one Express error handler. It logs the error and returns a generic 500 page with no stack trace.

![Process view](diagrams/sa-process.svg)

## Physical view
- One host or container runs one Node 22 process on port 3000.
- A reverse proxy in front of the process ends TLS, sends HSTS and limits the request rate for each client IP.
- `catalog.db` is on a persistent volume. A daily copy of the file is the backup.
- A restart policy starts the process again when it stops. A probe calls `GET /health`.
- Product images and `placeholder.svg` are files in `public/`, served by `express.static` at `/static`.
- The only trust boundary is the Internet to the reverse proxy.

![Physical view](diagrams/sa-physical.svg)

## Decisions
| ID | Decision | Record |
|---|---|---|
| ADR-01 | Store the catalog in one SQLite file with better-sqlite3 | [ADR-01](adr/ADR-01.md) |
| ADR-02 | Cache results 60 s in process and 60 s in the browser (H-01, REQ-17) | [ADR-02](adr/ADR-02.md) |
| ADR-03 | Serve HTML pages and a JSON API from the same Express app | [ADR-03](adr/ADR-03.md) |
| ADR-04 | Page with LIMIT and OFFSET, configurable page size, 404 out of range | [ADR-04](adr/ADR-04.md) |

## Threats
STRIDE threats. Each one links to an ASVS control.
Data flow: browser to reverse proxy to app (crosses the Internet boundary). The catalog is public, read-only and has no login.
Repudiation: no real threat. Shoppers are anonymous and cannot change data.

| ID | Threat | STRIDE | Control | ASVS |
|---|---|---|---|---|
| TH-01 | SQL injection through `category`, `page` or the product ID | Tampering | Bound parameters only. Check `page` and ID as whole numbers and `category` against `^[a-z0-9-]{1,50}$` | v5.0.0-1.2.4 |
| TH-02 | Stored XSS through a product name or description on a page | Tampering | The `html` tag escapes every value for HTML. No raw HTML from data | v5.0.0-1.2.1 |
| TH-03 | Bad link from a category slug or an image path | Tampering | Encode slugs with `encodeURIComponent`. Accept only relative image paths under `/static/` | v5.0.0-1.2.2 |
| TH-04 | Many unique query values fill the cache memory or load the database | Denial of service | Reject bad input before the cache. LRU with 1000 keys. Rate limit in the proxy | v5.0.0-2.2.1 |
| TH-05 | A network attacker reads or changes a page, for example a price | Tampering | TLS on all external connections at the proxy | v5.0.0-12.2.1 |
| TH-06 | A fake site or a downgrade to HTTP | Spoofing | Publicly trusted certificate. HSTS header | v5.0.0-3.4.1 |
| TH-07 | Internal fields or a stack trace in a response | Information disclosure | Map rows to data objects with shown fields only. Generic 500 page | v5.0.0-15.3.1 |
| TH-08 | A write request to the catalog changes data | Elevation of privilege | No write routes. Only GET and HEAD. Other methods give 405 | v5.0.0-8.2.1 |
| TH-09 | A known flaw in Express or better-sqlite3 | Elevation of privilege | `npm audit` in CI. Update high and critical findings in 30 days or less | v5.0.0-15.2.1 |
| TH-10 | The browser reads a response as the wrong content type | Tampering | Set `Content-Type` with `charset=utf-8` on every response | v5.0.0-4.1.1 |

## Quality answers
| Characteristic | Target (from requirements) | How the design meets it |
|---|---|---|
| Functional suitability | 100% of REQ-01..REQ-17 scenarios pass | Each REQ maps to a route and a rule (Scenarios view). Cucumber features keep the `@REQ-nn` tags |
| Performance efficiency | p95 500 ms or less at 50 requests/s, 10,000 products | Indexed SQLite queries take a few ms (ADR-01). Cache hits skip SQLite (ADR-02). QE runs a load test with 10,000 seeded products |
| Compatibility | 2 latest versions of Chrome, Firefox, Safari, Edge | Server HTML and CSS only. No client JavaScript (ADR-03) |
| Interaction capability | WCAG 2.2 AA, 0 errors. 360 px and wider | Semantic HTML, `nav` with `aria-label` for paging, `alt` = product name, fluid CSS from 360 px. Tests run an axe check |
| Reliability | 99.5% each month | Restart policy and `/health` probe. 1 instance is allowed 3.6 h of downtime each month. Daily backup of `catalog.db` |
| Security | 0 high or critical OWASP Top 10 findings. GET only | Threats TH-01..TH-10. Other methods give 405 (TH-08) |
| Maintainability | 80% or more line coverage of catalog code | `createApp(deps)` with SQLite `:memory:` in tests. `c8` measures coverage in CI |
| Flexibility | Page size is configuration, 0 code changes | `PAGE_SIZE` environment variable, default 20, checked at start (ADR-04) |
| Safety | N/A | N/A: read-only public data, as the requirements state |

## Open questions
### Q1. What does the catalog deliver to the browser?
Why it matters: The WCAG and browser targets need pages, but the code repo is an API only (ADR-03).

| Option | Result | Cost |
|---|---|---|
| A. HTML pages and a JSON API in the same Express app | Meets all page targets. No build step | Two outputs to test |
| B. JSON API only. Pages come in a later PBI | Smaller PBI | WCAG, browser and message targets move to the later PBI |
| C. JSON API and a single-page app | Rich client | New build step and framework |

Default used: A
Reviewer action: choose A, B or C

### Q2. Which data store does the catalog use?
Why it matters: It sets how many app instances can run and what the operator must run (ADR-01).

| Option | Result | Cost |
|---|---|---|
| A. SQLite file with better-sqlite3 | No database server. 1 app instance | Native module in the build |
| B. PostgreSQL server | Many app instances | A database server to run and back up |

Default used: A
Reviewer action: choose A or B
