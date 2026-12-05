---
artifact: plan
pbi: 2
status: approved
harness_version: 1.10.1
template_version: 1.1.0
upstream:
  solution.md: 5fa5588c45a0d073e115ce7a7593e71dfa6da2f2
decisions:
  Q1: A (default)
  Q2: A (default)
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

# Plan: Shopping cart

## Summary
8 tasks (T-01..T-08) deliver the cart of solution.md and ADR-01..ADR-04. Each task gives one PR into `develop`.
Critical path: T-01 → T-02 → T-03 → T-04 → T-05 → T-07 → T-08 (7 PRs). T-06 runs in parallel.

## Tasks
One task gives one PR. Each task lists the REQ tags it covers.

| ID | Task | REQ | Depends on | Size |
|---|---|---|---|---|
| T-01 | Stock data and config (ADR-02): `stock` column in `schema.sql`, `ALTER TABLE` in `open.js`, seed values, `findStock(ids)` with `json_each`, no cache. `CART_MAX_LINES`, `CART_TTL_DAYS`, `CART_SOURCE_TIMEOUT_MS` checked at start. Add cart code to `c8`. Unit tests | REQ-05, REQ-06, REQ-13, REQ-19 | none | S |
| T-02 | Cart inputs and source: payload codec (JSON shape and line limit, TH-01, TH-02; old cart is empty), quantity input check, product source `findMany(ids)` with timeout (ADR-04, TH-06). Unit tests | REQ-05, REQ-08, REQ-13, REQ-19, REQ-20 | T-01 | M |
| T-03 | Cart service: all cart rules of the Scenarios view, data objects with shown fields only, no HTTP code. Unit tests with a source stub | REQ-01, REQ-02, REQ-06, REQ-07, REQ-08, REQ-09, REQ-10, REQ-11, REQ-14, REQ-15, REQ-16, REQ-17, REQ-18, REQ-19, REQ-20, REQ-23 | T-02 | M |
| T-04 | Show the cart: cart views, `GET /cart`, `POST /cart/view`, mount in `app.js`. JSON only, 4 kB limit, `no-store`, CSP, `errorHandler` (TH-01, 03, 04, 07, 08). `role="status"`, labels, 360 px CSS, `<noscript>`. Features | REQ-03, REQ-10, REQ-11, REQ-12, REQ-13, REQ-16, REQ-17, REQ-18, REQ-20 | T-03 | M |
| T-05 | Change the cart: 3 change routes (add, set quantity, delete), status 400, 404, 409, 503, `data-cart` only on success. Check that the proxy rate limit covers these routes (TH-05). Test that no route writes the catalog (TH-09). Features | REQ-01, REQ-02, REQ-06, REQ-07, REQ-08, REQ-09, REQ-14, REQ-15, REQ-19, REQ-23 | T-04 | M |
| T-06 | Browser store: pure functions in `public/cart.js` (ES module) to read, write and clear `shoplite.cart`, with the 30-day expiry. Read the store just before each use. Node unit tests | REQ-04, REQ-05, REQ-21 | none | S |
| T-07 | Cart page script: load through `/cart/view`, send forms with `fetch`, write `data-cart`, swap `<main>` with `DOMParser` and `replaceChildren` (TH-04), move focus, `storage` event. Playwright and axe setup (Q1). Browser tests | REQ-04, REQ-05, REQ-21, REQ-22 | T-05, T-06 | M |
| T-08 | Add from the product page: "Add to cart" form in `catalog/views.js`, send it with `cart.js`, open `/cart` on success, show a reject on the product page. CSP on this page (Q2). Browser and axe tests | REQ-01, REQ-02, REQ-08, REQ-14, REQ-15, REQ-19, REQ-21 | T-07 | S |

Size: S = 1 or 2 commits, M = 3 or 4 commits. Each commit has 300 changed lines or fewer and 10 files or fewer.

## Order
1. T-01 and T-06 in parallel
2. T-02
3. T-03
4. T-04
5. T-05
6. T-07
7. T-08

## Definition of Done
- [ ] Code and tests merged into `develop` through one PR.
- [ ] Every linked scenario passes. A scenario of a REQ in many tasks passes when the last of these tasks merges.
- [ ] Lint and analyzers pass.
- [ ] Commits follow Conventional Commits and have a `Refs:` footer.
- [ ] Each commit has 300 changed lines or fewer and 10 files or fewer.
- [ ] Line coverage of cart code is 80% or more (`c8`).
- [ ] `npm audit` shows 0 high or critical findings.
- [ ] Each threat control of the task (TH-nn) has a test.
- [ ] Pages: the axe check shows 0 WCAG 2.2 AA errors.

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| Existing products get stock 0 after the column change (ADR-02) | Every add is rejected until stock is set | T-01 seeds stock values. Operations set stock before release |
| The `ALTER TABLE` step fails on an existing `catalog.db` | The app does not start | T-01 tests an old-schema file. Copy the file before deploy |
| Browser tests need a tool or browsers that CI does not have | T-07 blocks T-08 | T-07 sets up and checks the CI install first (Q1) |
| The proxy rate limit of PBI #1 does not cover POST cart routes | TH-05 control is missing | T-05 tests it and changes the `Caddyfile` if necessary |
| The pages of T-04 and T-05 do not work in a browser before T-07 | A partial release shows a broken cart | Release the cart only after T-08 |
| Safari deletes the store after 7 days with no visit (solution Q4) | REQ-05 does not keep 30 days in Safari | Document the limit. QE tests the expiry in other browsers |
| p95 target is not met with the extra `/cart/view` round trip | Performance target fails late | QE runs the 50-line load test after T-05 |
| Reviewer changes a default of solution Q2 or Q3 | Q2: T-04, T-07, T-08 change. Q3: T-01, T-02 change | Plan follows the defaults. The product source hides the data store |

## Open questions
### Q1. Can T-07 add a development dependency for browser tests?
Why it matters: REQ-04, REQ-21 and REQ-22 need a real browser. solution.md names Playwright with axe, but also says "No new npm package".

| Option | Result | Cost |
|---|---|---|
| A. Yes. "No new npm package" applies to runtime only. Add or reuse Playwright and axe as development dependencies | Automated browser scenarios | Longer CI run and browser install |
| B. No new package of any type. QE tests the browser scenarios by hand if the tools are not there | No new dependency | No automated proof of the browser behavior |

Default used: A
Reviewer action: choose A or B

### Q2. Does the product page with the add form also send the CSP?
Why it matters: This page runs `cart.js`, which reads the store (TH-03). solution.md gives the CSP only to the cart router.

| Option | Result | Cost |
|---|---|---|
| A. Yes. Send `script-src 'self'` on the product page too | TH-03 control covers both pages with the script | Small change in the catalog router |
| B. No. Only the cart router sends the CSP | Same as the text of the Logical view | The product page has no script limit |

Default used: A
Reviewer action: choose A or B
