---
artifact: adr-madr
pbi: 1
status: approved
harness_version: 1.4.2
template_version: 1.1.0
upstream:
  requirements.md: b6cc9e19a2971175a297d6b0be9153665c357561
decisions: {}
template: adr-madr
---
# ADR-03: Serve HTML pages and a JSON API from the same Express app

## Context and problem statement
The requirements describe pages and messages for a shopper (REQ-04 to REQ-09, REQ-15).
The quality targets ask for WCAG 2.2 AA and 4 browsers. The code repo is an Express API with no front end.
We must choose what the catalog code delivers to the browser.

## Decision drivers
- The WCAG, browser and 360 px targets apply to pages, so this PBI must deliver pages.
- The Cucumber and supertest tests in the repo test HTTP responses.
- No build step and no client framework for version 1.
- Catalog endpoints accept only GET (Security target).

## Considered options
- A. Server-rendered HTML pages (`/products`, `/products/:id`) and a JSON API (`/api/products`, `/api/products/:id`, `/api/categories`). Both use one catalog service.
- B. JSON API only. A front end comes in a later PBI.
- C. JSON API and a single-page app (React or similar) with a build step.

## Decision outcome
Chosen option: "A", because it meets the page targets with HTML and CSS only, and keeps the JSON API for tests and later clients.
Views are JavaScript functions that build HTML with an `html` tagged template. The tag escapes every value (TH-02).
The pages need no client JavaScript.
The routers are thin. All rules for paging, filters and messages are in the catalog service, so both outputs agree.

## Consequences
- Good: the pages work with no client JavaScript in the 4 browsers. Semantic HTML makes WCAG AA checks easier to pass.
- Good: tests call the JSON API and check the HTML pages with supertest. No browser is necessary for most tests.
- Bad: two outputs to test and keep the same. The shared service limits this cost.
- Bad: if the team wants a single-page app later, the HTML views become unused (see Q1 in solution.md).
