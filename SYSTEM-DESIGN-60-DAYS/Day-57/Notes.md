# Day 57 — Classic Design: E-commerce, Inventory and Ticket Booking

**Learning outcome:** Design a production-style system from requirements, APIs, data model, architecture, scale estimates, correctness, reliability and operational trade-offs.

## Requirements
Catalog/search, cart, pricing, inventory, checkout, payment, order lifecycle, cancellation/refund and flash-sale/ticket allocation. Clarify oversell policy, reservation TTL, payment guarantees and inventory source of truth.

## Inventory correctness
Do not read stock into application memory and later decrement without concurrency control. Use atomic conditional update, row lock or reservation record with uniqueness. Reservation has expiry and state; expired reservations release stock through a reliable worker.

## Checkout Saga
1. Validate cart/prices.
2. Reserve inventory.
3. Authorize payment.
4. Confirm order.
5. Capture payment according to business policy.
6. Publish events via outbox.

Failure requires compensation: release inventory, void/refund payment, cancel order. Each step must be idempotent and observable.

## Ticket booking
For assigned seats, use unique constraint on event_id + seat_id and a short-lived hold. A hold expires; payment success finalizes. Avoid oversell by making seat allocation atomic.

## Architecture
```mermaid
flowchart LR
 C[Client] --> API[Checkout API]
 API --> O[Order service]
 O --> I[(Inventory DB)]
 O --> P[Payment service]
 O --> Q[(Event bus)]
 Q --> N[Notification]
 API --> CAT[Catalog/search]
```

## Interview follow-ups
- How prevent overselling? Atomic reservation/conditional decrement and unique constraints.
- How handle flash sale? Queue/admission control, per-SKU partitioning, precomputed stock and rate limits.
- What if payment succeeds but order confirmation fails? Saga state + retry/outbox/reconciliation.
- How avoid stale price? Validate price at checkout against authoritative pricing.
- How handle reservation expiry race? Conditional state transition with version/status.

## Exercise and answer
10,000 buyers compete for 100 seats. **Answer:** admission control/virtual queue, atomic seat holds with TTL, unique seat constraint, payment idempotency and hold expiry worker. Show explicit behavior when payment arrives after hold expiry.

## Further reading
- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [AWS Builders' Library](https://aws.amazon.com/builders-library/)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
