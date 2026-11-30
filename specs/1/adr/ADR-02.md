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
# ADR-02: Cache catalog results in process for 60 s and in the browser for 60 s

## Context and problem statement
The reviewer asked for a cache choice for the product list and product details, with the reason (handoff H-01).
A change to product data must show in the list, the filtered list and the details page in 5 minutes or less (REQ-17, BR-06).
The cache must also help the performance target: p95 500 ms or less at 50 requests/s.

## Decision drivers
- Worst-case data age 300 s or less, summed over all cache layers (REQ-17).
- Fewer database reads for the pages that most shoppers open (page 1, category list).
- No new server for version 1 (ADR-01: one app instance).
- Bounded memory, so that many different query values cannot fill the memory (TH-04).

## Considered options
- A. No cache. Each request reads SQLite.
- B. In-process TTL cache (60 s, LRU with 1000 keys) of service results, plus HTTP `Cache-Control: public, max-age=60`.
- C. Shared Redis cache with a TTL of 240 s.
- D. HTTP cache only: `Cache-Control: public, max-age=240` and a cache in the reverse proxy.

## Decision outcome
Chosen option: "B", because the worst-case age is 60 s + 60 s = 120 s, which is 180 s less than the 300 s limit.
It needs no new server and it removes most database reads for repeated pages.
The cache key is the validated query: kind, product ID or category slug, and page number.
The app does not start when `CACHE_TTL_S + HTTP_MAX_AGE_S` is more than 300. This keeps REQ-17 true after a configuration change.
Option D was rejected because nobody can clear a browser cache, and the proxy configuration is not in the code repo.

## Consequences
- Good: REQ-17 holds with a 180 s margin. A data change shows in 120 s or less on every page.
- Good: about 10 MB of memory or less (1000 keys of 10 KB or less).
- Bad: a shopper can see a price that is up to 120 s old. BR-06 allows this.
- Bad: each app instance has its own cache. With more instances the data age is still 120 s or less, but the instances can show different data for up to 60 s.
- Bad: the seed job cannot clear the cache. The TTL is the only expiry.
