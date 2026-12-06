---
artifact: requirements
pbi: 62
status: approved
harness_version: 1.16.3
template_version: 1.1.0
upstream:
  project:brief.md: 87582c04d29528ec80f7a7cae7032600be699df7
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: A (default)
template: requirements
section_lines:
  User stories: 30
  Definition of Ready: 12
  Context: 20
  Requirements: 40
  Scenarios: 120
  Business rules: 20
  Quality requirements: 15
  Open questions: 60
no_na:
  - Summary
  - Problem
  - Scope
  - User stories
  - Requirements
  - Scenarios
  - Quality requirements
---

# Requirements: Foundation: deployment base

## Summary
We build the deployment base of ShopLite for the team that deploys it and for the viewers of the demo.
The system has a deploy command, a smoke test, a daily backup and one thin page that loads over HTTPS.
It has no shop feature. Checkout (P-01) needs this base.

## Problem
ShopLite has a proxy Dockerfile but no deploy method, no restart policy, no backup and no check that a deploy works.
Checkout, payment and order view (P-01 to P-03) cannot go to the `demo` environment without it.
Team members cannot prove that the merged code runs.

## Value
- One command deploys the merged code, and one command proves that it runs (goal G-03: no paid service).
- Each later PBI adds one smoke check. A broken deploy shows in 1 command, not in a manual test.
- P-01, which is high priority, can start after this PBI.

## Scope
- The environment `demo` on one host, run with Docker Compose (architecture ADR-01).
- The deploy command and the smoke test.
- The daily backup of the database, with no order rows.
- One thin page that is deployed and loads over HTTPS.

## Out of scope
- Shop features: checkout, payment and order view (P-01 to P-03).
- A second environment, a public DNS name or a separate server (architecture Q1).
- A paid service, a real secret and a payment provider.
- A load test of the p95 target (see Q2).

## User stories
| ID | As a | I want | So that |
|---|---|---|---|
| US-01 | team member | to run one deploy command on the merged code | the `demo` environment runs this version, and an error stops the deploy |
| US-02 | team member | to run one smoke test after a deploy | I know in 30 seconds or less that the deployed system works |
| US-03 | viewer | to open one thin page over HTTPS | I see that the demo is up |
| US-04 | team member | a daily backup of the database | I can restore the catalog data after a loss |

## Definition of Ready
- [x] Each story passes INVEST.
- [x] Scope and out of scope are clear.
- [x] Every open question has a default.

## Context
N/A: the architecture (`specs/_project/diagrams/sa-physical.svg`) already shows the actors, the proxy, the app and the volume. A second diagram adds nothing.

## Requirements
One statement per requirement. Use "shall". Use measurable values.

| ID | Requirement | Story |
|---|---|---|
| REQ-01 | The system shall start the services `proxy`, `app` and `backup` in the Compose project `shoplite` when the command `sh src/deploy/deploy.sh` runs. | US-01 |
| REQ-02 | The deploy command shall stop at the first failed step and exit with a code that is not 0. | US-01 |
| REQ-03 | The deploy command shall tag each image it builds with the ID of the commit that it deploys. | US-01 |
| REQ-04 | The deploy command shall run the seed job with `--if-empty`, so that existing data stays. | US-01 |
| REQ-05 | The deploy command shall exit with a code that is not 0 when a service is not healthy 120 seconds after the start. | US-01 |
| REQ-06 | The system shall publish only the ports 80 and 443, and only from the service `proxy`. | US-01 |
| REQ-07 | The system shall restart each service after a stop, unless a person stopped it (`restart: unless-stopped`). | US-01 |
| REQ-08 | The service `app` shall answer `GET /health` with status 200 when it is ready. | US-01, US-02 |
| REQ-09 | The smoke test shall check that `GET /health` through the proxy gives status 200. | US-02 |
| REQ-10 | The smoke test shall check that the product list holds 1 or more products. | US-02 |
| REQ-11 | The smoke test shall check that the cart page gives status 200. | US-02 |
| REQ-12 | The smoke test shall check that an HTTP request to port 80 gets a redirect to HTTPS. | US-02 |
| REQ-13 | The smoke test shall check that the thin page gives status 200 over HTTPS. | US-02, US-03 |
| REQ-14 | The smoke test shall print the name of each failed check and exit with a code that is not 0 when 1 or more checks fail. | US-02 |
| REQ-15 | The smoke test shall use only Node.js built-in modules. | US-02 |
| REQ-16 | The system shall serve the thin page over HTTPS with the text "ShopLite" and a link to the product list, and with no checkout, payment or order element. | US-03 |
| REQ-17 | The service `backup` shall write one copy of the database each day with the SQLite backup function. | US-04 |
| REQ-19 | The smoke test shall accept an untrusted certificate only for the host name `localhost`. | US-02 |
| REQ-20 | Each backup copy shall hold 0 order rows. | US-04 |
| REQ-18 | The deploy command shall keep the stored data and exit with code 0 when the person runs it again on the same commit or on an earlier commit. | US-01 |

## Scenarios
Each scenario has the tag of the requirement it proves.

```gherkin
Feature: Deployment base
  @REQ-01
  Scenario: Deploy starts the services
    Given a host with Docker and the merged code
    When a team member runs the deploy command
    Then the services proxy, app and backup run in the project "shoplite"

  @REQ-02
  Scenario: A failed step stops the deploy
    Given the image build of "app" fails
    When a team member runs the deploy command
    Then the command runs no later step and exits with a code that is not 0

  @REQ-03
  Scenario: Images carry the commit ID
    Given the code is at commit "abc1234"
    When a team member runs the deploy command
    Then each built image has the tag "abc1234"

  @REQ-04
  Scenario: Seed keeps existing data
    Given the database holds 3 products
    When a team member runs the deploy command
    Then the database still holds the same 3 products

  @REQ-05
  Scenario: An unhealthy service fails the deploy
    Given the service "app" does not become healthy
    When 120 seconds pass after the start
    Then the deploy command exits with a code that is not 0

  @REQ-06
  Scenario: Only the proxy publishes ports
    Given the deploy finished
    When a team member lists the published ports
    Then only the service "proxy" publishes 80 and 443

  @REQ-07
  Scenario: A stopped service restarts
    Given the deploy finished
    When the process of the service "app" exits by itself
    Then Docker starts the service "app" again

  @REQ-08
  Scenario: Health check
    Given the service "app" is ready
    When a client sends GET /health to the app
    Then the status is 200

  @REQ-09
  Scenario: Smoke test checks health
    Given the system runs
    When the smoke test runs
    Then the check "health" passes with status 200 through the proxy

  @REQ-10
  Scenario: Smoke test checks the product list
    Given the database holds 1 or more products
    When the smoke test runs
    Then the check "products" passes

  @REQ-11
  Scenario: Smoke test checks the cart page
    Given the system runs
    When the smoke test runs
    Then the check "cart page" passes with status 200

  @REQ-12
  Scenario: Smoke test checks the redirect
    Given the system runs
    When the smoke test sends a request to port 80
    Then it gets a redirect to an HTTPS address

  @REQ-13
  Scenario: Smoke test checks the thin page
    Given the system runs
    When the smoke test requests the thin page over HTTPS
    Then the check "thin page" passes with status 200

  @REQ-14
  Scenario: Smoke test reports a failed check
    Given the product list holds 0 products
    When the smoke test runs
    Then it prints "products" as failed and exits with a code that is not 0

  @REQ-19
  Scenario Outline: Certificate trust depends on the host name
    Given the proxy uses an untrusted certificate
    When the smoke test connects to "<host>"
    Then the connection is <result>
    Examples:
      | host        | result   |
      | localhost   | accepted |
      | example.org | rejected |

  @REQ-16
  Scenario: The thin page has no shop feature
    Given the system runs
    When a viewer opens the thin page over HTTPS
    Then the page shows "ShopLite" and a link to the product list
    And the page has no checkout, payment or order element

  @REQ-15
  Scenario: Smoke test has no outside dependency
    Given the smoke test file
    When a team member lists its imports
    Then each import is a Node.js built-in module

  @REQ-17
  Scenario: Daily backup writes a copy
    Given the service "backup" runs
    When 1 day passes
    Then 1 new copy of the database exists

  @REQ-20
  Scenario: Backup copy has no orders
    Given the database holds 5 products and 2 orders
    When the daily backup runs
    Then the copy holds 5 products and 0 orders

  @REQ-18
  Scenario: Deploy again keeps data
    Given the system runs from commit "abc1234" with stored data
    When a team member runs the deploy command on the earlier commit "9f8e7d6"
    Then the command exits with code 0 and the stored data is the same
```

## Business rules
| ID | Rule |
|---|---|
| BR-01 | The only deployed environment is `demo` (architecture D-07). |
| BR-02 | The deploy files are in `src/deploy/`: `compose.yaml`, `app.Dockerfile`, `.dockerignore`, `deploy.sh`, `smoke.js`, `backup.js`. |
| BR-03 | The deploy uses no paid service and no external system at run time (G-03). |
| BR-04 | No secret value is in a repo, an image or a log. ShopLite has no secret now. |
| BR-05 | A rollback is a deploy of the earlier good commit. |
| BR-06 | A later PBI adds one read-only smoke check for each new page that needs no existing order. |

## Quality requirements
ISO/IEC 25010:2023. Targets use the brief.

| Characteristic | Target |
|---|---|
| Functional suitability | 20 of 20 scenarios pass on a clean host. A smoke test with 0 failed checks follows each deploy. |
| Performance efficiency | The deploy ends in 10 minutes or less on a clean host. The smoke test ends in 30 seconds or less. The thin page has p95 500 ms or less at 50 requests/s (brief). |
| Compatibility | The thin page loads in the latest 2 versions of Chrome, Edge, Firefox and Safari, from a width of 360 px (brief). |
| Interaction capability | The thin page has 1 heading and 1 link, and no horizontal scroll at 360 px width. The deploy needs 2 commands. |
| Reliability | Availability 99.0% each month on one host (brief). The restart policy brings a stopped service back in 60 seconds or less. |
| Security | OWASP ASVS 5.0 level 1 (brief). The proxy redirects HTTP to HTTPS. Only ports 80 and 443 are open. No secret in a repo, image or log. |
| Maintainability | All deploy files are in `src/deploy/`. A new smoke check is 1 function. The smoke test has 0 dependencies outside Node.js. |
| Flexibility | A new service or volume needs a change in 1 file, `compose.yaml`, and 0 changes in `deploy.sh`. |
| Safety | N/A: ShopLite is a sample shop with made-up data. It has no risk to life, health or the environment. |

## Open questions
### Q1. Which role runs the deploy?
Why it matters: The PBI names no role for the person who deploys, and the brief names only shoppers and viewers.

| Option | Result | Cost |
|---|---|---|
| A. Use "team member" for any person of the team | The stories stay generic | The role is not an official role |
| B. Use "maintainer" with the right to deploy | A clear owner | A role that the PBI does not define |
| C. Use only the DevOps step of the harness | Fewer actors | A person cannot run the command by hand |

Default used: A
Why the default: It adds no new role and fits the architecture, which says "a person".
Reviewer action: choose A, B or C

### Q2. Does this PBI include the load test for the p95 target?
Why it matters: The architecture says that P-04 or P-01 must confirm p95 500 ms at 50 requests/s. The brief names missing evidence as a risk.

| Option | Result | Cost |
|---|---|---|
| A. No. P-01 runs the load test | P-04 stays thin | Evidence comes later |
| B. Yes. P-04 runs it on the thin page and the product list | Early evidence on the deployed base | More work, and a test tool on the host |
| C. No load test in the project | Less work | The brief target has no proof |

Default used: A
Why the default: The PBI says "thin" and "no shop features". P-01 adds the load that matters.
Reviewer action: choose A, B or C

### Q3. Which address has the thin page?
Why it matters: The smoke test and the viewer need one fixed address.

| Option | Result | Cost |
|---|---|---|
| A. `/foundation`, a new static page | No change to catalog pages | A page that P-01 may remove |
| B. `/`, the home address | The first page of the demo | It may change the catalog start page |
| C. `/health` shows a page | No new route | Mixes the health check with a page |

Default used: A
Why the default: It touches no existing page.
Reviewer action: choose A, B or C
