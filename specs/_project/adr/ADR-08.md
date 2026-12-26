---
artifact: adr-madr
pbi: 55
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  plan.md: 5c951388954f8dc425638636de9dd1e66b6c0bb5
decisions: {}
template: adr-madr
---

# ADR-08: Run the order cleanup in app at start and on an hourly timer

## Context and problem statement
The system must delete each order 30 days after its creation, and check at least once every 24 hours (REQ-16, SC-06).
The app has one instance on one host (ADR-01, ADR-02). The `backup` service already removes order rows from each copy (D-05).
The cleanup can run in `app`, or as a separate job.

## Decision drivers
- Check at least once every 24 hours, also after a restart (REQ-16).
- No new service, host change or root right (ADR-01).
- One writer for the SQLite file, with short writes (ADR-02).
- Easy to test with a fixed clock.

## Considered options
- A. `app` runs the cleanup once at start, then on a timer each `CLEANUP_INTERVAL_MIN` minutes (default 60, 1 to 1440). The timer does not block exit.
- B. A separate Compose service, the same image as `app`, that runs the cleanup in a loop.
- C. A host cron job or a systemd user timer that runs a cleanup script in the `app` container.

## Decision outcome
Chosen option: "A", because it needs no new service or host setup, and the restart policy restarts it with `app`.
The start run covers a long stop. An hourly timer gives 24 or more chances each day, so a failed run does not miss the 24-hour limit.
The `DELETE` uses the index `orders_created_at` (ADR-06), so it is one short write and does not block requests.
Each run logs the deleted count and no personal data (architecture TH-11).

## Consequences
- Good: one function, one config variable, no change to the deploy files.
- Good: a unit test calls the function with a fixed time (29, 30 and 31 days, T-05).
- Bad: if `app` stays down for more than 24 hours, no cleanup runs. The start run then deletes the old orders first.
- Bad: with 2 or more `app` instances, each runs the cleanup. The `DELETE` is idempotent, so this is safe but wasteful. A second host needs a shared database first (ADR-02), and then this ADR must be reviewed.
- Bad: the backup job still runs on its own schedule. Backups have no orders (D-05), so the 2 jobs do not need to share a schedule.
- Bad: option B adds a second writer process to the SQLite file. Option C needs host setup outside Compose, which a person must do (ADR-01).
- Architecture change: the Process view says "at start and then each day". Change it to "at start and then each `CLEANUP_INTERVAL_MIN` minutes (default 60)".
