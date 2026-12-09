# Day 56 — Classic Design: Payment System and Ledger

**Learning outcome:** Design a production-style system from requirements, APIs, data model, architecture, scale estimates, correctness, reliability and operational trade-offs.

## Requirements and invariants
Create payment, authorize/capture, refund, handle provider callbacks, reconcile status and maintain auditable financial records. Invariants: never double-charge for one logical request; ledger entries balance; state transitions are valid; every external operation is traceable.

## Payment state machine
Possible states: CREATED → AUTHORIZATION_PENDING → AUTHORIZED → CAPTURE_PENDING → CAPTURED; failure/cancel/refund states are explicit. Model provider uncertainty as PENDING/UNKNOWN, not automatically FAILED.

## Idempotency
Client sends stable idempotency key. Server stores key, request hash and operation result under unique constraint. Same key/same payload returns same operation; same key/different payload is rejected. Provider calls should use provider idempotency keys where supported.

## Ledger
Use double-entry accounting: every transaction posts equal debit and credit entries. Do not update a single mutable balance as the only audit record. Balance can be a derived projection; ledger entries are authoritative. Reconciliation compares internal records with provider/bank settlement reports.

## Architecture
```mermaid
flowchart LR
 C[Client] --> API[Payment API]
 API --> DB[(Payment DB + ledger + outbox)]
 DB --> W[Provider worker]
 W --> P[Payment provider]
 P --> CB[Webhook handler]
 CB --> DB
 DB --> R[Reconciliation]
```

## Failure handling
If provider times out after processing, query status or retry with same idempotency key. Webhooks may duplicate or arrive out of order; verify signatures, dedupe event IDs and validate state transitions. Reconciliation catches missing/mismatched events.

## Interview follow-ups
- Why ledger not balance-only? Auditability, correction and financial invariants.
- What if payment provider response lost? Ambiguous state; query/retry idempotently and reconcile.
- How prevent duplicate webhook? Unique provider event ID and idempotent state transition.
- What is double-entry? Every posting has balanced debit/credit.
- Can Saga refund always undo charge? Refund is a new operation and can fail; track compensation and reconciliation.

## Exercise and answer
Client retries after timeout; provider charged once but response was lost. **Answer:** same idempotency key maps to original payment; retrieve provider status; do not create a new payment; update local state through verified response/webhook and reconcile.

## Further reading
- [Stripe idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Stripe webhooks](https://docs.stripe.com/webhooks)
- [Modern Treasury ledger guide](https://www.moderntreasury.com/journal)
