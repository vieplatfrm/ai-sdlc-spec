---
artifact: adr-madr
pbi: 56
status: approved
harness_version: 1.24.0
template_version: 1.1.0
upstream:
  plan.md: 1d38bf958d889392d0ac5a3d730b89d41697e1ad
decisions: {}
template: adr-madr
---

# ADR-07: Stop double requests with a client-made token and a unique index

## Context and problem statement
A shopper can submit the place-order form 2 or more times: a double click, a retry or a slow network.
The system must create at most 1 order for the same checkout token (REQ-13, architecture TH-04).
Payment (P-02, PBI 56) has the same problem: a repeated request must not pay twice (SC-03, PBI 56 REQ-10, REQ-11). Both must use one pattern.
Updated for PBI 56: a later write route needs one rule for a repeat on a record that is already done.

## Decision drivers
- At most 1 order for each checkout form, also when 2 requests arrive at the same time (REQ-13).
- No partial order, and the second request gets the same result as the first (REQ-15).
- No session, no sign-in and no extra round trip (guest checkout).
- One pattern that P-02 can use again.
- A retry after a lost answer gets the same success, but a new form cannot change a done record (PBI 56 REQ-10, REQ-11).

## Considered options
- A. The browser makes a random token (`crypto.randomUUID()` or 16 random bytes) when it opens the page. The server stores it in a UNIQUE column, and looks it up inside the same immediate transaction.
- B. The server issues a token with `GET /checkout`, stores it as "open", and accepts each token one time only.
- C. No token. Reject a second order with the same cart and delivery details in a short time window.

## Decision outcome
Chosen option: "A", because it needs no server state before placement and no extra request.
The lookup and the insert run in one `immediate` transaction, and SQLite has one writer. So 2 equal requests cannot both insert. The UNIQUE index is the last guard.
A token that already has an order returns that order, with status 200.
The server checks the token shape: 22 to 64 characters of `[A-Za-z0-9_-]`. Another shape gives 400.
P-02 uses the same pattern: a client-made payment token with a UNIQUE index, in one immediate transaction. P-02 also changes the state only with `UPDATE ... WHERE payment_state = 'unpaid'`.
Repeat rule for all write routes (updated for PBI 56). Apply these checks in this order, inside the one immediate transaction:

| Case | Answer |
|---|---|
| Same token, target already done with this token | Replay: the same success answer, status 200. Write nothing |
| Other token, target already done | 409 with a fixed message (payment: "Order is already paid"). Write nothing |
| Token already used for another target | 400. Write nothing |
| Guarded update changes 0 rows | Roll back. 409 with the same fixed message |

A later write route (for example a refund) uses this table. A change of the rule needs an update of this ADR.

## Consequences
- Good: 1 query and 1 index. No table of open tokens and no expiry job.
- Good: a retry after a lost answer gets the same order reference.
- Bad: the server cannot check that a token is random. A known token returns its order reference, so a weak token harms only the client that made it. The page uses 128 random bits, so a guess of another token has no real chance (TH-05).
- Bad: a reused token with a changed cart returns the first order and ignores the change. This is correct for a repeated submit. The page makes a new token after a success.
- Bad: after the cleanup deletes an order, its token can make a new order. The page makes a new token on each load, so this does not occur in normal use.
- Bad: option B needs a token table, an expiry and one more request. Option C can block 2 real equal orders and gives no exact rule.
- Good: a lost answer and a double click give the same success. A stale page on a paid order gets a clear 409.
- Bad: after a page reload the token is new, so a retry of a paid order gives 409, not the replay. The state stays correct.
- Architecture change: none. The Process view says one transaction for each order and one payment state change.
