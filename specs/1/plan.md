---
artifact: plan
pbi: 1
status: approved
harness_version: 1.4.3
template_version: 1.1.0
upstream:
  solution.md: 4d96d502b401d243266c6efbd851f5b6adcfebd1
decisions:
  Q1: A (default)
template: plan
section_lines:
  Tasks: 40
  Order: 15
  Definition of Done: 12
  Risks: 15
  Open questions: 60
no_na:
- Summary
- Tasks
- Definition of Done
---
# Plan: Product catalog

## Summary
8 tasks (T-01..T-08) deliver the read-only catalog of solution.md and ADR-01..ADR-04. Each task gives one PR into `develop`.
Critical path: T-01 → T-02 → T-03 → T-05 → T-06 → T-08 (6 PRs). T-04 and T-07 run in parallel after T-03 and T-06.

## Tasks
One task gives one PR. Each task lists the REQ tags it covers.

| ID | Task | REQ | Depends on | Size |
|---|---|---|---|---|
| T-01 | App base: `src/config.js` (`PAGE_SIZE` 1 to 20, `CACHE_TTL_S` + `HTTP_MAX_AGE_S` 300 or less, `DB_PATH`; stop at start on a bad value). Change `createApp()` to `createApp(deps)`. Add the error handler (generic 500, TH-07), `charset=utf-8` (TH-10), `c8` coverage | REQ-01, REQ-17 | none | S |
| T-02 | Data: `db/schema.sql` (ADR-01 tables and indexes, WAL), catalog repository with bound parameters only (TH-01), sort `name COLLATE NOCASE, id`, LIMIT/OFFSET and COUNT, category join. `db/seed.js` with sample data. Unit tests on SQLite `:memory:` | REQ-01, REQ-03, REQ-10, REQ-11, REQ-12 | T-01 | M |
| T-03 | Catalog service: input checks (`page` 1 to 10,000, ID whole number, slug `^[a-z0-9-]{1,50}$`), paging rules of ADR-04, messages, price format "9.50 EUR", data objects with shown fields only (TH-06, TH-07). Unit tests | REQ-03, REQ-04, REQ-05, REQ-06, REQ-09, REQ-13, REQ-15, REQ-16 | T-02 | M |
| T-04 | Result cache: TTL 60 s, LRU 1000 keys, key = validated query (ADR-02, TH-04). Wrap the repository calls. Injectable clock for tests. `@REQ-17` scenario | REQ-17 | T-03 | S |
| T-05 | JSON API router: `GET /api/products`, `/api/products/:id`, `/api/categories`. GET and HEAD only, other methods 405 (TH-08). `Cache-Control: public, max-age=60`. Cucumber features with `@REQ-nn` tags | REQ-01, REQ-02, REQ-04, REQ-05, REQ-06, REQ-07, REQ-09, REQ-10, REQ-11, REQ-15, REQ-16 | T-03 | M |
| T-06 | Web pages, list: `html` escape tag (TH-02), layout, `GET /products?page=n`, paging `nav` with `aria-label`, `/static` and `placeholder.svg`, fluid CSS from 360 px, axe check. Cucumber features | REQ-01, REQ-02, REQ-03, REQ-04, REQ-05, REQ-06, REQ-08, REQ-16 | T-05 | M |
| T-07 | Web pages, details: `GET /products/:id`, all categories, image or placeholder, `alt` = name, "Product not found" 404. Cucumber features | REQ-07, REQ-08, REQ-09, REQ-16 | T-06 | S |
| T-08 | Web pages, filter: category list, `?category=<slug>` with `encodeURIComponent` (TH-03), "Clear filter" link to `/products`, "No products in this category". Cucumber features | REQ-10, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15 | T-06 | M |

Size: S = 1 or 2 commits, M = 3 or 4 commits. Each commit has 300 changed lines or fewer and 10 files or fewer.

## Order
1. T-01
2. T-02
3. T-03
4. T-04 and T-05 in parallel
5. T-06
6. T-07 and T-08 in parallel

## Definition of Done
- [ ] Code and tests merged into `develop` through one PR.
- [ ] Every linked scenario passes.
- [ ] Lint and analyzers pass.
- [ ] Commits follow Conventional Commits and have a `Refs:` footer.
- [ ] Each commit has 300 changed lines or fewer and 10 files or fewer.
- [ ] Line coverage of catalog code is 80% or more (`c8`).
- [ ] `npm audit` shows 0 high or critical findings.
- [ ] Each threat control of the task (TH-nn) has a test.
- [ ] Pages: the axe check shows 0 WCAG 2.2 AA errors.

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| `better-sqlite3` has no prebuilt binary for the CI or build host | Install fails, T-02 blocks the critical path | Pin Node 22 in CI. Check the install in the first commit of T-02 |
| Cache hides data changes in tests | `@REQ-17` scenario is slow or flaky | Inject the clock into the cache (T-04). Never wait in real time |
| HTML pages and JSON API show different rules | REQ scenarios pass on one output and fail on the other | All rules in the service (T-03). Routers are thin. Same feature data for both |
| Reviewer chooses Q1 B or C or Q2 B in solution.md | T-02, T-06, T-07 and T-08 change | Plan follows the merged defaults. The repository hides SQLite (ADR-01) |
| Load and proxy targets (TLS, HSTS, rate limit) are not in the code repo | TH-04, TH-05, TH-06 controls are not tested in a task | QE runs the load test. Operations configure the proxy. See Q1 |

## Open questions
### Q1. Who delivers the reverse proxy configuration (TLS, HSTS, rate limit)?
Why it matters: TH-04, TH-05 and TH-06 depend on the proxy. No task in the code repo covers it.

| Option | Result | Cost |
|---|---|---|
| A. Operations configure the proxy outside this PBI. QE checks it at release | Plan stays at 8 tasks | Controls are not in the code repo |
| B. Add task T-09: proxy configuration file and a test in the code repo | All controls are in one place | 1 more PR. The proxy product must be chosen |

Default used: A
Reviewer action: choose A or B
