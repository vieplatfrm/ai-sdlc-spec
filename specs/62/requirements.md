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
  Q4: A (default)
  Q5: A (default)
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
ShopLite has no defined way to deploy, no restart rule, no backup and no check that a deploy works (brief item P-04).
Checkout, payment and order view (P-01 to P-03) cannot run in a demo without it.
Team members cannot prove that the merged code runs.

## Value
- One command deploys the merged code, and one command proves in 30 seconds or less that it runs (goal G-03: no paid service).
- Each later PBI adds one smoke check. A broken deploy shows in 1 command, not in a manual test.
- P-01, which has high priority, can start after this PBI.

## Scope
- One deployed environment on one host (brief quality target: availability on one host).
- The deploy command and the smoke test.
- The daily backup of the database, with no order rows.
- One thin page that is deployed and loads over HTTPS.

## Out of scope
- Shop features: checkout, payment and order view (P-01 to P-03).
- A second environment, a paid service, a real secret and a payment provider.
- A load test of the p95 target (see Q2).
- Changes to the catalog and cart pages.

## User stories
| ID | As a | I want | So that |
|---|---|---|---|
| US-01 | team member | to run one deploy command on the merged code | the environment runs this version, and an error stops the deploy |
| US-02 | team member | to run one smoke test after a deploy | I know in 30 seconds or less that the deployed system works |
| US-03 | viewer | to open one thin page over HTTPS | I see that the demo is up |
| US-04 | team member | a daily backup of the database | I can restore the catalog data after a loss |

## Definition of Ready
- [x] Each story passes INVEST.
- [x] Scope and out of scope are clear.
- [x] Every open question has a default.

## Context
N/A: the system has one user group at the edge and no external system. A diagram adds nothing to the table of stories.

## Requirements
One statement per requirement. Use "shall". Use measurable values.

| ID | Requirement | Story |
|---|---|---|
| REQ-01 | The system shall provide one deploy command that starts ShopLite from the merged code on the host. | US-01 |
| REQ-02 | The deploy command shall stop at the first failed step and exit with a code that is not 0. | US-01 |
| REQ-03 | The deploy command shall print the ID of the commit that it deploys. | US-01 |
| REQ-04 | The deploy command shall keep 100% of the stored data and exit with code 0 when it runs again on the same commit or on an earlier commit. | US-01 |
| REQ-05 | The deploy command shall exit with a code that is not 0 when the app is not ready 120 seconds after the start. | US-01 |
| REQ-06 | The system shall accept connections from outside the host only on the ports 80 and 443. | US-01 |
| REQ-07 | The system shall start the app again within 60 seconds after the app process exits, unless a person stopped it. | US-01 |
| REQ-08 | The app shall answer `GET /health` with status 200 when it is ready. | US-01, US-02 |
| REQ-09 | The smoke test shall check that `GET /health` gives status 200 through the public entry point. | US-02 |
| REQ-10 | The smoke test shall check that the product list holds 1 or more products. | US-02 |
| REQ-11 | The smoke test shall check that the cart page gives status 200. | US-02 |
| REQ-12 | The smoke test shall check that an HTTP request to port 80 gets a redirect to HTTPS. | US-02 |
| REQ-13 | The smoke test shall check that the thin page gives status 200 over HTTPS. | US-02, US-03 |
| REQ-14 | The smoke test shall print the name of each failed check and exit with a code that is not 0 when 1 or more checks fail. | US-02 |
| REQ-15 | The smoke test shall end in 30 seconds or less on a running system. | US-02 |
| REQ-16 | The thin page shall show the text "ShopLite" and a link to the product list. | US-03 |
| REQ-17 | The smoke test shall accept an untrusted certificate only for the host name `localhost`. | US-02 |
| REQ-18 | The system shall write one complete copy of the database each day. | US-04 |
| REQ-19 | Each backup copy shall hold 0 order rows. | US-04 |
| REQ-20 | The system shall keep the newest 7 backup copies and delete older copies. | US-04 |
| REQ-21 | The thin page shall have no checkout, payment or order element. | US-03 |

## Scenarios
Each scenario has the tag of the requirement it proves.

```gherkin
Feature: Deployment base

  @REQ-01
  Scenario: Deploy starts ShopLite
    Given a host and the merged code
    When a team member runs the deploy command
    Then ShopLite runs and answers requests

  @REQ-02
  Scenario: A failed step stops the deploy
    Given the build step fails
    When a team member runs the deploy command
    Then the command runs no later step and exits with a code that is not 0

  @REQ-03
  Scenario: Deploy prints the commit ID
    Given the code is at commit "abc1234"
    When a team member runs the deploy command
    Then the output holds "abc1234"

  @REQ-04
  Scenario Outline: Deploy again keeps data
    Given ShopLite runs from commit "abc1234" with 3 products stored
    When a team member runs the deploy command on commit "<commit>"
    Then the command exits with code 0 and the 3 products are still stored
    Examples:
      | commit  |
      | abc1234 |
      | 9f8e7d6 |

  @REQ-05
  Scenario: A not ready app fails the deploy
    Given the app does not become ready
    When 120 seconds pass after the start
    Then the deploy command exits with a code that is not 0

  @REQ-06
  Scenario Outline: Only two ports are open
    Given the deploy finished
    When a client connects to port <port> from outside the host
    Then the connection is <result>
    Examples:
      | port | result   |
      | 80   | accepted |
      | 443  | accepted |
      | 3000 | refused  |

  @REQ-07
  Scenario: A stopped app starts again
    Given the deploy finished
    When the app process exits by itself
    Then the app answers requests again within 60 seconds

  @REQ-08
  Scenario: Health check
    Given the app is ready
    When a client sends GET /health
    Then the status is 200

  @REQ-09
  Scenario: Smoke test checks health
    When the smoke test runs on a running system
    Then the check "health" passes

  @REQ-10
  Scenario: Smoke test checks the product list
    Given the database holds 1 or more products
    When the smoke test runs
    Then the check "products" passes

  @REQ-11
  Scenario: Smoke test checks the cart page
    When the smoke test runs on a running system
    Then the check "cart page" passes

  @REQ-12
  Scenario: Smoke test checks the redirect
    Given ShopLite runs
    When the smoke test sends a request to port 80
    Then it gets a redirect to an HTTPS address

  @REQ-13
  Scenario: Smoke test checks the thin page
    Given ShopLite runs
    When the smoke test requests the thin page over HTTPS
    Then the check "thin page" passes

  @REQ-14
  Scenario: Smoke test reports a failed check
    Given the product list holds 0 products
    When the smoke test runs
    Then it prints "products" as failed and exits with a code that is not 0

  @REQ-15
  Scenario: Smoke test is short
    Given ShopLite runs
    When the smoke test runs
    Then it ends in 30 seconds or less

  @REQ-16
  Scenario: The thin page content
    Given ShopLite runs
    When a viewer opens the thin page over HTTPS
    Then the page shows "ShopLite" and a link to the product list

  @REQ-21
  Scenario: The thin page has no shop feature
    Given ShopLite runs
    When a viewer opens the thin page over HTTPS
    Then the page has no checkout, payment or order element

  @REQ-17
  Scenario Outline: Certificate trust depends on the host name
    Given the entry point uses an untrusted certificate
    When the smoke test connects to "<host>"
    Then the connection is <result>
    Examples:
      | host        | result   |
      | localhost   | accepted |
      | example.org | rejected |

  @REQ-18
  Scenario: Daily backup writes a copy
    Given ShopLite runs
    When 1 day passes
    Then 1 new complete copy of the database exists

  @REQ-19
  Scenario: Backup copy has no orders
    Given the database holds 5 products and 2 orders
    When the daily backup runs
    Then the copy holds 5 products and 0 orders

  @REQ-20
  Scenario: Old copies are deleted
    Given 7 backup copies exist
    When the daily backup writes the 8th copy
    Then 7 copies remain and the oldest copy is gone
```

## Business rules
| ID | Rule |
|---|---|
| BR-01 | The only deployed environment is one host (brief Q5, Q6). |
| BR-02 | The deploy uses no paid service and no external system at run time (goal G-03). |
| BR-03 | No secret value is in a repo, a build output or a log. ShopLite has no secret now. |
| BR-04 | A rollback is a deploy of the earlier good commit. |
| BR-05 | A later PBI adds one smoke check for each new page that needs no existing order. |
| BR-06 | Order rows live 30 days or less (brief Q7), so backups hold no order rows. |

## Quality requirements
ISO/IEC 25010:2023. Targets use the brief.

| Characteristic | Target |
|---|---|
| Functional suitability | 21 of 21 requirements have a passing scenario. A smoke test with 0 failed checks follows each deploy. |
| Performance efficiency | The deploy ends in 10 minutes or less on a clean host. The smoke test ends in 30 seconds or less. The thin page has p95 500 ms or less at 50 requests/s (brief; proof in Q2). |
| Compatibility | The thin page loads in the latest 2 versions of Chrome, Edge, Firefox and Safari, from a width of 360 px (brief). |
| Interaction capability | The thin page has 1 heading and 1 link, and no horizontal scroll at 360 px width. A deploy with a smoke test needs 2 commands. |
| Reliability | Availability 99.0% each month on one host (brief). A stopped app starts again in 60 seconds or less. |
| Security | OWASP ASVS 5.0 level 1 (brief). HTTP redirects to HTTPS. Only ports 80 and 443 are open. 0 secrets in a repo, build output or log. |
| Maintainability | A new smoke check is 1 function. The smoke test has 0 dependencies outside the runtime of the app. |
| Flexibility | N/A: the PBI has one environment by design (BR-01). A second environment is out of scope. |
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
Why the default: It adds no new role.
Reviewer action: choose A, B or C

### Q2. Does this PBI include the load test for the p95 target?
Why it matters: The brief names missing evidence for the performance target as a risk.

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
| A. `/foundation`, a new page | No change to catalog pages | A page that P-01 may remove |
| B. `/`, the home address | The first page of the demo | It may change the catalog start page |
| C. `/health` shows a page | No new route | Mixes the health check with a page |

Default used: A
Why the default: It touches no existing page.
Reviewer action: choose A, B or C

### Q4. How many backup copies does the system keep?
Why it matters: It sets REQ-20 and the disk use.

| Option | Result | Cost |
|---|---|---|
| A. 7 copies | One week of history | Small disk use |
| B. 30 copies | One month of history | More disk use |
| C. 1 copy | Least disk use | One bad copy loses all history |

Default used: A
Why the default: A sample shop needs a short history. The catalog is seed data.
Reviewer action: choose A, B or C

### Q5. Which certificate gives HTTPS?
Why it matters: The brief allows no paid service, and the PBI names no public host name.

| Option | Result | Cost |
|---|---|---|
| A. A self-made certificate | HTTPS with no cost and no host name | Browsers show a warning |
| B. A free public certificate | No browser warning | A public host name and an outside service |
| C. HTTP only | No certificate work | Fails the ASVS level 1 target |

Default used: A
Why the default: It keeps goal G-03 (no paid service). REQ-17 follows from this default. It matches Q1 of the project architecture (host `localhost`).
Reviewer action: choose A, B or C
