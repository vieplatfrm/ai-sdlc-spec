---
artifact: test-spec
pbi: 1
status: approved
harness_version: 1.4.5
template_version: 1.1.0
upstream:
  requirements.md: b6cc9e19a2971175a297d6b0be9153665c357561
  solution.md: 4d96d502b401d243266c6efbd851f5b6adcfebd1
  plan.md: dc5b1db92aec2e8a5feb4756d6b583c71625ee68
decisions:
  Q1: A (default)
  Q2: A (default)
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
# Test specification: Product catalog

## Summary
66 test cases: 36 unit (TC-01..TC-36), 20 integration (TC-37..TC-56) and 10 end-to-end (TC-57..TC-66).
Every REQ-01..REQ-17 scenario, every threat TH-01..TH-10 and each testable quality target has one or more test cases.
Open question Q1 (bad category slug) uses default A.

## Test cases
Unit = service, repository, cache, config, price or view on SQLite `:memory:` with a fake clock. Integration = Cucumber + supertest on `createApp(deps)`. End-to-end = real process, browser or load tool.

| ID | REQ | Scenario | Level | Expected result |
|---|---|---|---|---|
| TC-01 | REQ-01 | Service pages 5, 20, 45 products with page size 20 (outline) | unit | Page 1 has 5, 20, 20 products. Page 3 of 45 has 5 |
| TC-02 | REQ-01 | Config `PAGE_SIZE` values 0, 21, "abc", empty | unit | Config check fails. The app does not start |
| TC-03 | REQ-01 | Config `PAGE_SIZE` 5 with 12 products (Flexibility target) | unit | 3 pages of 5, 5, 2 products. 0 code changes |
| TC-04 | REQ-02 | Service list item for "Blue mug" | unit | Item has id, name, price, image only. No other fields (TH-07) |
| TC-05 | REQ-02 | List view renders one item | unit | Name, "9.50 EUR" and `img` with `alt` = product name |
| TC-06 | REQ-03 | Repository sorts "Cup", "Apron", "Bowl" | unit | Order "Apron", "Bowl", "Cup" |
| TC-07 | REQ-03 | Repository sorts "apple", "Banana" and 2 products with the same name | unit | Order "apple", "Banana". Same names in `id` order |
| TC-08 | REQ-03 | Repository reads all pages of 45 products | unit | Each product ID is on exactly 1 page. No ID is missing |
| TC-09 | REQ-04 | Service total pages for 0, 1, 20, 21, 45 products | unit | 1, 1, 1, 2, 3 pages |
| TC-10 | REQ-04 | Paging view on page 1, 2 and 3 of 3 | unit | "Page n of 3". No previous link on page 1. No next link on page 3 |
| TC-11 | REQ-05 | Service page 4 and page 9 with 45 products | unit | "Page not found". Page 3 is valid |
| TC-12 | REQ-05 | Service page values 0, -1, 1.5, "abc", 10001, "1 OR 1=1" (TH-01) | unit | "Page not found". The repository is not called |
| TC-13 | REQ-06 | Service page 1 with 0 products | unit | Empty list and "No products yet" |
| TC-14 | REQ-06 | Service page 2 with 0 products | unit | "Page not found" |
| TC-15 | REQ-07 | Service details for "Blue mug" with 2 categories | unit | Name, price, description, "Kitchen", "Gifts", image. No other fields (TH-07) |
| TC-16 | REQ-07 | `html` tag escapes `< > & " '` in a description (TH-02) | unit | Output has `&lt; &gt; &amp; &quot; &#39;`. No raw tag |
| TC-17 | REQ-08 | Service maps a product with no image, in list and details | unit | Image is `/static/placeholder.svg` |
| TC-18 | REQ-08 | Image paths `http://evil.test/x.png`, `../x.png`, `javascript:x` (TH-03) | unit | Image is `/static/placeholder.svg` |
| TC-19 | REQ-09 | Service details for ID 999 that does not exist | unit | "Product not found" |
| TC-20 | REQ-09 | Service details for IDs "abc", "0", "-1", "1.5", "1;DROP TABLE x" (TH-01) | unit | "Product not found". The repository is not called |
| TC-21 | REQ-10 | Repository categories: "Kitchen" 3 products, "Garden" 0 products | unit | "Kitchen" is in the list. "Garden" is not |
| TC-22 | REQ-11 | Repository filter "kitchen": "Blue mug", "Pan" (Kitchen), "Rake" (Garden) | unit | "Blue mug" and "Pan". No "Rake" |
| TC-23 | REQ-11 | Filter view links for slug "kitchen-tools" (TH-03) | unit | Link uses `encodeURIComponent` value. No raw slug text in `href` |
| TC-24 | REQ-12 | Repository filter "kitchen" and "gifts" for "Blue mug" with both (outline) | unit | "Blue mug" is in both lists, 1 time each |
| TC-25 | REQ-13 | Service filter "kitchen" with 25 products, pages 1, 2, 3 | unit | 20 products, 5 products, "Page not found". "Page 1 of 2" |
| TC-26 | REQ-14 | Filtered list view | unit | "Clear filter" link has `href="/products"` with no query |
| TC-27 | REQ-15 | Service filter "toys" (no category) and "garden" (0 products) | unit | Status ok, empty list, "No products in this category" |
| TC-28 | REQ-15 | Service filter slugs "Toys", "a'b", "", 51 characters (TH-01, Q1: A) | unit | Empty list, "No products in this category". Repository and cache are not called |
| TC-29 | REQ-16 | Price format outline: 950, 0, 5, 1200, 99999999 minor units EUR | unit | "9.50 EUR", "0.00 EUR", "0.05 EUR", "12.00 EUR", "999999.99 EUR" |
| TC-30 | REQ-17 | Cache with fake clock: read at 59 s and at 60 s after store | unit | Hit at 59 s. Miss and new repository read at 60 s |
| TC-31 | REQ-17 | Config `CACHE_TTL_S` + `HTTP_MAX_AGE_S` = 300 and = 301 | unit | 300: the app starts. 301: the app does not start |
| TC-32 | REQ-17 | Cache stores 1001 different keys (TH-04) | unit | Size stays 1000. The oldest key is gone |
| TC-33 | REQ-17 | Cache key for list, filter, details and page values | unit | Each validated query has its own key. Bad input makes no key |
| TC-34 | REQ-17 | Header middleware with `HTTP_MAX_AGE_S` 60 | unit | `Cache-Control: public, max-age=60` |
| TC-35 | REQ-10 | Service categories when 0 products | unit | Empty category list |
| TC-36 | REQ-01 | Error handler gets an error with a stack and SQL text (TH-07) | unit | Generic 500 body. No stack, no SQL, error is logged |
| TC-37 | REQ-01 | `@REQ-01 @REQ-04` outline on `/products` and `/api/products` | integration | Counts and "Page n of m" as in the Examples table |
| TC-38 | REQ-02 | `@REQ-02 @REQ-16` "Blue mug" in the list, HTML and JSON | integration | "Blue mug", "9.50 EUR" and its image |
| TC-39 | REQ-03 | `@REQ-03` sort scenario | integration | Order "Apron", "Bowl", "Cup" |
| TC-40 | REQ-04 | `@REQ-04` next page scenario | integration | Products 21 to 40. `nav` has `aria-label` |
| TC-41 | REQ-05 | `@REQ-05` page 9 of 45 products, HTML and JSON | integration | Status 404, "Page not found" |
| TC-42 | REQ-06 | `@REQ-06` empty catalog | integration | Status 200, "No products yet" |
| TC-43 | REQ-07 | `@REQ-07 @REQ-16` open "Blue mug", HTML and JSON | integration | All fields, "Kitchen" and "Gifts" |
| TC-44 | REQ-08 | `@REQ-08` placeholder outline, list and details | integration | `img src="/static/placeholder.svg"`. The file gives status 200 |
| TC-45 | REQ-09 | `@REQ-09` open ID 999 | integration | Status 404, "Product not found" |
| TC-46 | REQ-10 | `@REQ-10` categories scenario and `GET /api/categories` | integration | "Kitchen" can be chosen. "Garden" is not shown |
| TC-47 | REQ-11 | `@REQ-11` filter by "Kitchen" | integration | "Blue mug", "Pan". No "Rake" |
| TC-48 | REQ-12 | `@REQ-12` many categories outline | integration | "Blue mug" in "Kitchen" and in "Gifts" |
| TC-49 | REQ-13 | `@REQ-13` filtered list of 25 products | integration | First 20 in sort order, "Page 1 of 2" |
| TC-50 | REQ-14 | `@REQ-14` clear the filter | integration | Page 1 of the full list |
| TC-51 | REQ-15 | `@REQ-15` filter by "Toys" | integration | Status 200, empty list, "No products in this category" |
| TC-52 | REQ-17 | `@REQ-17` outline: price change, then 5 min on the fake clock | integration | "12.00 EUR" on list, filtered list and details |
| TC-53 | REQ-02 | Product name `<script>alert(1)</script>` on the list page (TH-02) | integration | Text is escaped. No `script` element in the page |
| TC-54 | REQ-01 | POST, PUT, PATCH, DELETE on all catalog routes. HEAD on all (TH-08) | integration | Write methods give 405. HEAD gives 200. Data is not changed |
| TC-55 | REQ-07 | Repository fails on details. JSON details for a seeded product (TH-07) | integration | Generic 500 page. JSON has only the shown fields |
| TC-56 | REQ-02 | `Content-Type` of all catalog responses (TH-10) | integration | Each header has `charset=utf-8` |
| TC-57 | REQ-17 | Caddy + app (T-09): read `Cache-Control` through the proxy | e2e | Header is `public, max-age=60`. Proxy keeps no copy |
| TC-58 | REQ-01 | Caddy + app: HTTP request and HTTPS response headers (TH-05, TH-06) | e2e | HTTP gives a redirect to HTTPS. HSTS header is set |
| TC-59 | REQ-01 | Caddy + app: requests above the rate limit from 1 IP (TH-04) | e2e | Proxy gives 429. Other IPs get 200 |
| TC-60 | REQ-01 | Load: list pages, 50 requests/s, 10,000 products, 5 min | e2e | p95 500 ms or less. 0 errors |
| TC-61 | REQ-11 | Load: filtered pages, same load as TC-60 | e2e | p95 500 ms or less. 0 errors |
| TC-62 | REQ-07 | Load: details pages, same load as TC-60 | e2e | p95 500 ms or less. 0 errors |
| TC-63 | REQ-04 | axe on list, filtered list and details at 360 px and 1280 px | e2e | 0 WCAG 2.2 AA errors. No horizontal scroll at 360 px |
| TC-64 | REQ-07 | Smoke on Chromium, Firefox, WebKit (for Safari) and Edge | e2e | List, filter and details work in each browser |
| TC-65 | REQ-01 | OWASP ZAP baseline scan and `npm audit` (TH-09) | e2e | 0 high or critical findings |
| TC-66 | REQ-01 | Stop the app process under the restart policy (Reliability) | e2e | Process starts again. `GET /health` gives 200 |

## Test data
- Feature data: each Gherkin scenario sets its own products in its `Given` steps. Steps write to SQLite `:memory:`.
- Fixture `tests/fixtures/catalog-45.json`: 45 products "Product 01".."Product 45", 1 category each.
- Fixture `tests/fixtures/catalog-kitchen.json`: "Blue mug" (950 EUR minor, "Kitchen" and "Gifts", image), "Pan", "Rake" ("Garden"), "Plain cup" (no image), "Garden" with 0 products.
- Hostile data: names and descriptions with `<script>`, quotes and `&`. Image paths with `http:`, `../` and `javascript:`.
- Bad input lists for `page`, product ID and `category` as in TC-12, TC-20 and TC-28.
- Load data: `db/seed.js --count 10000 --categories 50` makes 10,000 products in a file database.
- Clock: a fake clock is injected into the cache (T-04). No test waits in real time.
- Source: the test code makes all data. No production data is used.

## How to run
1. Run `npm ci` with Node 22.
2. Run unit tests: `npm run test:unit`.
3. Run integration tests: `npx cucumber-js tests/features/catalog`.
4. Run one REQ: `npx cucumber-js --tags @REQ-05`.
5. Measure coverage: `npx c8 --check-coverage --lines 80 --include "src/catalog/**" npm test` (Maintainability target).
6. Run the proxy tests (TC-57..TC-59): `npm run test:proxy`. This starts Caddy with the `caddy-ratelimit` plugin and the app.
7. Run the load tests (TC-60..TC-62): `node db/seed.js --count 10000`, start the app, then `k6 run tests/load/catalog.js`.
8. Run the browser tests (TC-63, TC-64): `npx playwright test`. Check real Safari by hand before release.
9. Run the scan (TC-65): `npm audit --audit-level=high` and the ZAP baseline scan on the running app.
10. CI runs steps 2 to 5 on each PR. Steps 6 to 9 run before a release.

## Coverage
| REQ | Test cases |
|---|---|
| REQ-01 | TC-01, TC-02, TC-03, TC-36, TC-37, TC-54, TC-58, TC-59, TC-60, TC-65, TC-66 |
| REQ-02 | TC-04, TC-05, TC-38, TC-53, TC-56 |
| REQ-03 | TC-06, TC-07, TC-08, TC-39 |
| REQ-04 | TC-09, TC-10, TC-40, TC-63 |
| REQ-05 | TC-11, TC-12, TC-41 |
| REQ-06 | TC-13, TC-14, TC-42 |
| REQ-07 | TC-15, TC-16, TC-43, TC-55, TC-62, TC-64 |
| REQ-08 | TC-17, TC-18, TC-44 |
| REQ-09 | TC-19, TC-20, TC-45 |
| REQ-10 | TC-21, TC-35, TC-46 |
| REQ-11 | TC-22, TC-23, TC-47, TC-61 |
| REQ-12 | TC-24, TC-48 |
| REQ-13 | TC-25, TC-49 |
| REQ-14 | TC-26, TC-50 |
| REQ-15 | TC-27, TC-28, TC-51 |
| REQ-16 | TC-29 (also the price checks in TC-38, TC-43) |
| REQ-17 | TC-30, TC-31, TC-32, TC-33, TC-34, TC-52, TC-57 |

## Open questions
### Q1. What does the catalog show for a category value that fails the slug check?
Why it matters: solution.md checks `category` against `^[a-z0-9-]{1,50}$` (TH-01) but does not give the result.

| Option | Result | Cost |
|---|---|---|
| A. Status 200, empty list, "No products in this category" | Same as REQ-15. Shopper sees no error page | Bad input looks like a valid empty category |
| B. Status 400 with the message "Bad request" | Clear signal for bad links | New message that is not in the requirements |

Default used: A
Reviewer action: choose A or B
