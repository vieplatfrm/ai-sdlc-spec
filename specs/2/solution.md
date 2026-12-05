---
artifact: solution-4plus1
pbi: 2
status: approved
harness_version: 1.10.1
template_version: 1.1.0
upstream:
  requirements.md: 13961b002b09084c6e454b9a159accf07d044786
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: A (default)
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

# Solution: Shopping cart

## Summary
Add a `src/cart/` module to the ShopLite Express app. A `__Host-cart` cookie keeps only product IDs and quantities (ADR-01).
On each cart open and change, the server reads current price and stock from the catalog SQLite (ADR-02). It uses no cache and a 3 s timeout (ADR-04).
Server HTML forms plus a small script update the cart without a reload (ADR-03).

## Scenarios view
| Use case | REQ-nn | Design element |
|---|---|---|
| UC-1 Add a product | REQ-01, 02, 06, 08, 14, 15, 19 | `POST /cart/lines` (`productId`, `quantity`). Form on the product page. No quantity gives 1 |
| UC-2 Change a quantity | REQ-07, 08, 14, 15, 19, 23 | `POST /cart/lines/:productId` (`quantity`). 0 removes the line |
| UC-3 Remove a line | REQ-09, 10, 23 | `POST /cart/lines/:productId/delete`. Needs no data source call |
| UC-4 Open the cart, see the total | REQ-03, 10, 11, 12, 13, 16, 17, 18, 20 | `GET /cart`. One `findStock(ids)` query. Totals in minor units, then `formatPrice` |
| UC-5 Keep the cart | REQ-04, 05, 21, 22 | Cookie `Max-Age` 30 days, written again on each change. `cart.js` swaps `<main>` |

Rules that the cart service applies:
- Quantity text must match `^\d+$`. Not 0 on an add (REQ-08). New line quantity above stock: 409 "Only N available" (REQ-14, REQ-15).
- A new product when the cart has `CART_MAX_LINES` lines: 409 "Cart is full" (REQ-06). An unknown product ID on an add: 404 "Product not found".
- Line above stock: flag and "Only N available", quantity kept, line stays in the total (REQ-16, REQ-17, BR-04).
- Product missing from the source: "Product not available", left out of the total (REQ-18). 0 lines: "Your cart is empty", "0.00 EUR" (REQ-10).
- A reject or a source failure does not write the cookie (REQ-08, REQ-14, REQ-19).

![Scenarios view](diagrams/sa-scenarios.svg)

## Logical view
- **Cart router**: `GET /cart` and 3 POST routes. Checks same origin on each POST (TH-03). Sets `Cache-Control: no-store` and a CSP.
- **Cart service**: all cart rules (Scenarios view). Returns data objects with shown fields only. No HTTP code.
- **Cart cookie codec**: parses and checks the cookie value, and writes it with the attributes of ADR-01.
- **Product source**: `async findMany(ids)` with the timeout of ADR-04. Calls the catalog repository, not the cached one (BR-06).
- **Catalog repository** (reuse): new `findStock(ids)` query. **price.js** (reuse): "9.50 EUR" format (REQ-12).
- **Cart views**: the cart page and the "Add to cart" form. The `html` tag escapes every value.
- **Config**: `CART_MAX_LINES` (50), `CART_TTL_DAYS` (30), `CART_SOURCE_TIMEOUT_MS` (3000), checked at start.

![Logical view](diagrams/sa-logical.svg)

## Development view
Code read: `src/app.js` (`createApp(deps)`), `src/config.js` (`wholeNumber`), `src/server.js`, `src/errors.js`.
Also read: `src/db/schema.sql` and `open.js` (no stock column), all of `src/catalog/`, `src/proxy/Caddyfile`, `package.json`, `cucumber.js`.
Reuse:
- `createApp(deps)`: mount the cart router when `deps.repository` exists. Tests inject SQLite `:memory:` and a source stub for timeouts.
- `formatPrice`, the `html` tag, `layout()`, `errorHandler`, `styles.css`, the `wholeNumber` config check.
- The Cucumber + supertest pattern with `@REQ-nn` tags, and Playwright with axe for REQ-22 and WCAG.
New: `src/cart/` (router, service, cookie, input, source, views), `src/public/cart.js`, `tests/features/cart/`. No new npm package.
Changed: `schema.sql`, `open.js` and `seed.js` (stock column), `catalog/repository.js` (`findStock`), `catalog/views.js` (add form), `config.js`, `app.js`.

![Development view](diagrams/sa-development.svg)

## Process view
- One Node process handles all requests. Each cart request reads the cookie, then runs one `findStock` query for up to 50 IDs.
- Change: router, codec, input check, line limit, source (3 s), stock check. Success: `Set-Cookie` and 303 to `/cart`.
- A reject or a timeout returns the cart page with the message (400, 409 or 503) and no `Set-Cookie`.
- `cart.js` sends the form with `fetch`, follows the 303 and puts the new `<main>` in the page. It moves focus to the message.
- Tabs share one cookie. Each request starts from the latest stored cart (REQ-21). Two requests in the same few ms can race (ADR-01).
- The seed job or an operator writes stock in a separate process. SQLite WAL lets it write while the app reads.

![Process view](diagrams/sa-process.svg)

## Physical view
- No new node. One host runs the Caddy proxy and one Node 22 process on port 3000, as in PBI #1.
- `catalog.db` on the persistent volume now also holds stock. The daily copy of the file stays the backup.
- The browser holds the `__Host-cart` cookie. The server keeps no cart data.
- The only trust boundary is the Internet to the reverse proxy. The cookie and the forms cross it.

![Physical view](diagrams/sa-physical.svg)

## Decisions
| ID | Decision | Record |
|---|---|---|
| ADR-01 | Keep the cart in a first-party cookie that the server reads | [ADR-01](adr/ADR-01.md) |
| ADR-02 | Add a stock column to the catalog products table and read it with no cache | [ADR-02](adr/ADR-02.md) |
| ADR-03 | Server HTML forms with a small script that updates the cart without a reload | [ADR-03](adr/ADR-03.md) |
| ADR-04 | Read the data source through a product source with a 3 s timeout, and fail closed | [ADR-04](adr/ADR-04.md) |

## Threats
STRIDE threats. Each one links to an ASVS control.
Data flows: browser to proxy to app, with the cart cookie and the cart forms (Internet boundary). The app to SQLite stays on the host.
Repudiation: no real threat. Shoppers are anonymous and the cart is their own data.

| ID | Threat | STRIDE | Control | ASVS |
|---|---|---|---|---|
| TH-01 | The shopper edits the cookie: bad IDs, huge quantities, more than 50 lines, a bad format | Tampering | Strict grammar, 4096 bytes or less, `CART_MAX_LINES` or less, unique safe whole numbers. A bad cookie is an empty cart and is cleared | v5.0.0-2.2.1 |
| TH-02 | The browser sends a price, a total or a stock value | Tampering | Forms and cookie carry only product ID and quantity. Price and stock come from SQLite on each request | v5.0.0-2.2.2 |
| TH-03 | Another site posts a form to `/cart/*` (CSRF) | Spoofing | `SameSite=Lax`. Reject a POST with `Sec-Fetch-Site: cross-site` or a foreign `Origin` with 403 | v5.0.0-3.5.1 |
| TH-04 | A subdomain or plain HTTP sets or reads the cart cookie | Spoofing | `__Host-` prefix, `Secure`, `Path=/`, `HttpOnly`. HSTS at the proxy | v5.0.0-3.3.1 |
| TH-05 | XSS through a product name on the cart page or through the swap of `<main>` | Tampering | The `html` tag escapes values. `cart.js` uses `DOMParser` and `replaceChildren`. CSP `script-src 'self'` | v5.0.0-1.2.1 |
| TH-06 | Many POST requests or large bodies load the app | Denial of service | Proxy rate limit for each client IP. Body limit 1 kB. One query for each request | v5.0.0-2.4.1 |
| TH-07 | A locked or slow data source holds requests | Denial of service | `CART_SOURCE_TIMEOUT_MS` timeout. Fail closed: 503, cookie unchanged (ADR-04) | v5.0.0-16.5.3 |
| TH-08 | A shared cache or the browser cache keeps a cart page | Information disclosure | `Cache-Control: no-store` on all cart answers | v5.0.0-14.3.2 |
| TH-09 | A stack trace or an SQL error in a cart answer | Information disclosure | Reuse `errorHandler`. Fixed messages only. Log the details on the server | v5.0.0-16.5.1 |
| TH-10 | A cart route changes catalog price or stock | Elevation of privilege | Cart code calls only read queries. No route writes the catalog | v5.0.0-8.2.1 |

## Quality answers
| Characteristic | Target (from requirements) | How the design meets it |
|---|---|---|
| Functional suitability | 100% of REQ-01..REQ-23 scenarios pass | Each REQ maps to a route and a rule (Scenarios view). Features keep the `@REQ-nn` tags |
| Performance efficiency | p95 1 s or less at 50 requests/s, 50 cart lines | One indexed query for 50 IDs takes a few ms (ADR-02). No client framework. QE runs a load test with 50-line cookies |
| Compatibility | 2 latest Chrome, Firefox, Safari, Edge | Standard HTML forms. `cart.js` uses only `fetch`, `DOMParser` and `replaceChildren`, which all 4 browsers have |
| Interaction capability | WCAG 2.2 AA, 0 errors. 360 px and wider | Labelled quantity inputs, `role="status"` message, focus moves to the message, fluid table from 360 px. axe in Playwright |
| Reliability | 99.5% each month. 0 cart lines lost after a failed change | Restart policy and `/health` from PBI #1. A failed change never writes the cookie (ADR-04) |
| Security | 0 high or critical OWASP Top 10 findings. 100% of totals use source prices | TH-01..TH-10. Totals use only `findStock` prices (TH-02) |
| Maintainability | 80% or more line coverage of cart code | Pure service and codec modules. Source stub in tests. Add `src/cart/**` to the `c8` include |
| Flexibility | 50 lines, 30 days, 3 s are configuration | `CART_MAX_LINES`, `CART_TTL_DAYS`, `CART_SOURCE_TIMEOUT_MS` in `config.js`, checked at start |
| Safety | N/A | N/A: no payment and no order, as the requirements state |

## Open questions
### Q1. Where does the cart live (ADR-01)?
Why it matters: It decides multi-tab behavior, server data and future sign-in work.

| Option | Result | Cost |
|---|---|---|
| A. `__Host-cart` cookie with IDs and quantities, read by the server | No server data, no client code needed | Rare race between 2 tabs. The shopper can edit the cookie |
| B. Browser `localStorage`, client JavaScript sends lines | Larger store | Pages need JavaScript. More client code |
| C. Server cart table, anonymous cart ID cookie | No race. Ready for sign-in | Server data, purge job, cart ID is a secret |

Default used: A
Reviewer action: choose A, B or C

### Q2. How does the page update without a reload (ADR-03)?
Why it matters: REQ-22 asks for no reload by the shopper. PBI #1 has no client JavaScript.

| Option | Result | Cost |
|---|---|---|
| A. Server forms plus a small `cart.js` that swaps `<main>` | No reload. Works without JavaScript too | First client script. Needs CSP and a browser test |
| B. Server forms only, POST then redirect | No client code | The browser loads a new page. REQ-22 can fail review |
| C. JSON cart API and a client-rendered page | Rich client | Two rendering paths, more code and tests |

Default used: A
Reviewer action: choose A, B or C

### Q3. Where does stock data come from (ADR-02, BR-05)?
Why it matters: No stock data exists in the code today.

| Option | Result | Cost |
|---|---|---|
| A. `stock` column in the catalog `products` table | One query, no new system | Existing products have stock 0 until set |
| B. Separate `stock` table in the same SQLite file | Stock apart from product data | One join and one more table |
| C. External inventory service over HTTP | Real inventory | A service that does not exist yet |

Default used: A
Reviewer action: choose A, B or C
