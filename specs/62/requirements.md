---
artifact: requirements-technical
pbi: 62
status: approved
harness_version: 1.19.1
template_version: 1.1.0
upstream:
  project:brief.md: 87582c04d29528ec80f7a7cae7032600be699df7
  project:architecture.md: d1141a6e9d1e9f026c2a8f4839b789c7378dbcbc
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: A (default)
template: requirements-technical
section_lines:
  Requirements: 40
  Scenarios: 120
  Quality requirements: 15
  Open questions: 60
no_na:
  - Summary
  - Problem
  - Scope
  - Requirements
  - Scenarios
  - Quality requirements
---

# Technical requirements: Foundation: deployment base

## Summary
This PBI builds the deployment base of ShopLite: the `demo` environment, the deploy command, the smoke test, the daily backup and one thin page.
The project needs it to prove that merged code runs on the one host with no paid service (goal G-03).

## Problem
ShopLite has no deploy command, no smoke test, no restart rule and no backup (brief item P-04). No person can prove that the merged code runs in `demo`.
P-01 (checkout) depends on P-04. P-02 and P-03 depend on P-01. All three wait for this PBI.

## Scope
- The `demo` environment on one host, as the Compose project `shoplite` on rootless Podman, with the services `proxy`, `app` and `backup`.
- The deploy files in `src/deploy/`: `compose.yaml`, `app.Dockerfile`, `.dockerignore`, `deploy.sh`, `smoke.js` and `backup.js`.
- The deploy command `sh src/deploy/deploy.sh` and the smoke command `node src/deploy/smoke.js`.
- The health check `GET /health` of `app`.
- The daily backup of the SQLite file, with no order rows.
- One thin page that is deployed and loads over HTTPS.

## Out of scope
- Shop features: checkout, payment and order view (P-01 to P-03).
- Changes to the catalog and cart pages (issues #1 and #2).
- A second deployed environment, a paid service, a real secret and a public DNS name (architecture Q1).
- The `commands` block in `harness-overrides.yaml` of the code repo. A person adds it.
- The load test of the p95 target (Q2).

## Requirements
One statement per requirement. Use "shall". Use measurable values. Use the names of the project architecture (environments, files, commands).

| ID | Requirement |
|---|---|
| REQ-01 | The file `src/deploy/compose.yaml` shall define the Compose project `shoplite` with exactly the services `proxy`, `app` and `backup`. |
| REQ-02 | The command `sh src/deploy/deploy.sh` shall start all services of `shoplite` from the checked-out commit and exit with code 0 when all services are running and `app` is healthy. |
| REQ-03 | The deploy command shall stop at the first failed step and exit with a code that is not 0. |
| REQ-04 | The deploy command shall exit with a code that is not 0 when `app` is not healthy 120 seconds after the start of the services. |
| REQ-05 | The deploy command shall tag each built image with the commit ID and print that commit ID. |
| REQ-06 | The deploy command shall keep 100% of the stored products when it runs again on the same commit or on an earlier commit. |
| REQ-07 | The deploy command shall use the values in `~/.config/shoplite/demo.env` when the file exists, and exit with code 0 when the file does not exist. |
| REQ-08 | The `shoplite` project shall accept connections from outside the host only on the HTTP port and the HTTPS port of `proxy`. The defaults are 8080 and 8443, and the host file can set other ports from 1024 up. |
| REQ-09 | The `shoplite` project shall make `app` answer requests again 60 seconds or less after the `app` process exits, unless a person stopped it. |
| REQ-10 | The `app` service shall answer `GET /health` with status 200 in 1 second or less when it is ready. |
| REQ-11 | The command `node src/deploy/smoke.js` shall run the checks `health`, `products`, `cart page`, `redirect` and `thin page`. |
| REQ-12 | The smoke command shall print the name of each failed check and exit with a code that is not 0 when 1 or more checks fail. |
| REQ-13 | The smoke command shall end in 30 seconds or less on a running `demo` environment. |
| REQ-14 | The file `src/deploy/smoke.js` shall load only Node.js built-in modules. |
| REQ-15 | The smoke command shall accept an untrusted certificate only for the host name `localhost`. |
| REQ-16 | The thin page shall answer with status 200 over HTTPS and show the text "ShopLite" and 1 link to the product list. |
| REQ-17 | The thin page shall contain 0 checkout, payment or order elements. |
| REQ-18 | The `backup` service shall write 1 copy of the SQLite file each day, with 0 order rows and all other rows. |
| REQ-19 | The `backup` service shall keep the newest 7 copies and delete older copies. |
| REQ-20 | The code repo, the built images and the service logs shall contain 0 secret values. |
| REQ-21 | The `shoplite` services shall open 0 connections to hosts outside the `demo` host at run time. |

## Scenarios
Each scenario has the tag of the requirement it proves.

```gherkin
Feature: Deployment base of ShopLite

  @REQ-01
  Scenario: Compose file defines the project
    When a person runs "podman compose -f src/deploy/compose.yaml config --services"
    Then the output lists exactly "proxy", "app" and "backup"

  @REQ-02
  Scenario: Deploy starts all services
    Given the merged default branch is checked out on the demo host
    When a person runs "sh src/deploy/deploy.sh"
    Then the command exits with code 0 and "podman compose ps" shows 3 running services

  @REQ-03
  Scenario: A failed step stops the deploy
    Given the build of the app image fails
    When a person runs the deploy command
    Then the command starts no service and exits with a code that is not 0

  @REQ-04
  Scenario: An app that is not healthy fails the deploy
    Given "GET /health" never answers with status 200
    When a person runs the deploy command
    Then the command exits with a code that is not 0 at 120 seconds or less after the start

  @REQ-05
  Scenario: Deploy tags images with the commit
    Given the checked-out commit is "abc1234"
    When a person runs the deploy command
    Then the output holds "abc1234" and each built image has the tag "abc1234"

  @REQ-06
  Scenario: Deploy again keeps the products
    Given demo runs commit "abc1234" with 3 products stored
    When a person runs the deploy command on "abc1234" and then on the earlier commit "9f8e7d6"
    Then each run exits with code 0 and the 3 products are still stored

  @REQ-07
  Scenario: Host file is optional
    Given the file "~/.config/shoplite/demo.env" does not exist
    When a person runs the deploy command, adds the file with 1 variable value and runs it again
    Then each run exits with code 0 and the second run makes app use that value

  @REQ-08
  Scenario Outline: Only the proxy ports are open
    Given the deploy finished
    When a client on another host connects to <port>
    Then the connection is <result>
    Examples:
      | port                        | result   |
      | the HTTP port of the proxy  | accepted |
      | the HTTPS port of the proxy | accepted |
      | port 3000                   | refused  |

  @REQ-09
  Scenario: The app starts again after it exits
    Given the deploy finished
    When the app process exits by itself
    Then "GET /health" answers with status 200 in 60 seconds or less

  @REQ-10
  Scenario: Health check answers
    Given app is ready
    When a client sends "GET /health"
    Then the status is 200 in 1 second or less

  @REQ-11
  Scenario: Smoke command runs all checks
    Given demo runs and holds 1 or more products
    When a person runs "node src/deploy/smoke.js"
    Then the checks "health", "products", "cart page", "redirect" and "thin page" pass

  @REQ-12
  Scenario: Smoke command reports a failed check
    Given the product list holds 0 products
    When a person runs the smoke command
    Then the output names "products" as failed and the exit code is not 0

  @REQ-13
  Scenario: Smoke command is short
    When a person runs the smoke command on a running demo environment
    Then it ends in 30 seconds or less

  @REQ-14
  Scenario: Smoke file has no package dependency
    When a person lists the modules that "src/deploy/smoke.js" loads
    Then each module is a Node.js built-in module

  @REQ-15
  Scenario Outline: Certificate trust depends on the host name
    Given the entry point uses an untrusted certificate
    When the smoke command connects to "<host>"
    Then the connection is <result>
    Examples:
      | host        | result   |
      | localhost   | accepted |
      | example.org | rejected |

  @REQ-16 @REQ-17
  Scenario: The thin page loads with no shop feature
    Given demo runs
    When a viewer opens the thin page over HTTPS
    Then the status is 200, the page shows "ShopLite" and 1 link to the product list
    And the page has 0 checkout, payment or order elements

  @REQ-18
  Scenario: Daily backup has no orders
    Given the database holds 5 products and 2 orders
    When the daily backup runs
    Then 1 new copy exists and it holds 5 products and 0 orders

  @REQ-19
  Scenario: Old copies are deleted
    Given 7 backup copies exist
    When the daily backup writes the 8th copy
    Then 7 copies remain and the oldest copy is gone

  @REQ-20
  Scenario: No secret values
    When a secret scanner checks the code repo, the built images and the service logs
    Then it reports 0 findings

  @REQ-21
  Scenario: No outside connections
    Given the deploy finished
    When the smoke command runs and a person records the outgoing connections of the services
    Then the record holds 0 connections to hosts outside the demo host
```

## Quality requirements
ISO/IEC 25010:2023. Give a measurable target or `N/A: <reason>`.

| Characteristic | Target |
|---|---|
| Functional suitability | 21 of 21 requirements have a passing scenario. Each deploy is followed by a smoke run with 0 failed checks. |
| Performance efficiency | Deploy on a clean host ends in 10 minutes or less. Smoke run ends in 30 seconds or less. Thin page p95 500 ms or less at 50 requests/s (brief; proof in Q2). |
| Compatibility | The thin page loads in the latest 2 versions of Chrome, Edge, Firefox and Safari, at a width of 360 px or more (brief). |
| Interaction capability | A deploy with its check needs 2 commands. Each failed smoke check prints its name. The thin page has no horizontal scroll at 360 px. |
| Reliability | Availability 99.0% each month on one host (brief). `app` answers again 60 seconds or less after its process exits. |
| Security | OWASP ASVS 5.0 level 1 (brief). HTTP redirects to HTTPS. Only the 2 ports of `proxy` are open. 0 secret values in repos, images or logs. |
| Maintainability | A new smoke check adds 1 function to `smoke.js`. `smoke.js` has 0 package dependencies. |
| Flexibility | A rollback is 1 deploy of the earlier good commit and ends in 10 minutes or less. |
| Safety | N/A: ShopLite is a sample shop with made-up data. It has no risk to life, health or the environment. |

## Open questions
### Q1. Which address has the thin page?
Why it matters: The smoke command and the viewer need one fixed address. The architecture names no address.

| Option | Result | Cost |
|---|---|---|
| A. `/foundation`, a new page | No change to the catalog pages | A page that a later PBI can remove |
| B. `/`, the home address | The first page of the demo | It can change the catalog start page |
| C. `/health` shows a page | No new route | It mixes the health check with a page |

Default used: A
Why the default: It touches no existing page, and the catalog and cart stay as they are (brief Q5).
Reviewer action: choose A, B or C

### Q2. Does this PBI include the load test for the p95 target?
Why it matters: The architecture says a load test in P-04 or P-01 must confirm the p95 target.

| Option | Result | Cost |
|---|---|---|
| A. No. P-01 runs the load test | P-04 stays thin | The evidence comes later |
| B. Yes. P-04 runs it on the thin page and the product list | Early evidence on the deployed base | More work, and a load tool on the host |
| C. No load test in the project | Less work | The brief target has no proof |

Default used: A
Why the default: The PBI says "thin page" and "no shop features". P-01 adds the load that matters.
Reviewer action: choose A, B or C

### Q3. How many backup copies does the `backup` service keep?
Why it matters: It sets REQ-19 and the disk use. The architecture says "each day" but gives no number.

| Option | Result | Cost |
|---|---|---|
| A. 7 copies | One week of history | Small disk use |
| B. 30 copies | One month of history | More disk use |
| C. 1 copy | Least disk use | One bad copy loses all history |

Default used: A
Why the default: A sample shop needs a short history. The catalog is seed data.
Reviewer action: choose A, B or C
