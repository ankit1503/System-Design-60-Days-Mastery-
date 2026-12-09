# Day 27 — Distributed Transactions: 2PC, Saga and the Outbox Pattern

**Learning outcome:** Explain the distributed-systems guarantee, identify assumptions and failure cases, and defend the design in an interview.

## 1. The dual-write problem

Suppose an order service commits an order row and then publishes OrderCreated to a broker. If the database commit succeeds but publishing fails, consumers never learn about the order. If the event publishes first but the DB transaction rolls back, consumers see an event for an order that does not exist.

This is the dual-write problem.

## 2. Two-phase commit (2PC)

2PC uses a coordinator and participants:
1. Prepare: participants promise they can commit and persist prepared state.
2. Commit/abort: coordinator tells all participants the final decision.

2PC can provide atomic commit across participating transactional resources but can block if coordinator failure leaves participants uncertain. It adds coordination latency and requires compatible resource managers. It is not a universal solution for arbitrary HTTP services.

## 3. Saga

A saga breaks a long business transaction into local transactions with compensating actions.

Example checkout:
1. Create pending order.
2. Reserve inventory.
3. Authorize payment.
4. Confirm order.

If payment fails, release inventory and cancel the pending order. Compensation is a new business action, not a magical rollback; some actions (email sent, external shipment) may not be perfectly reversible.

Sagas can be orchestration-based (central coordinator) or choreography-based (services react to events). Orchestration is easier to visualize; choreography reduces central control but can become difficult to trace.

## 4. Transactional outbox

Store the business change and an event row in the same local database transaction. A separate publisher reads unsent outbox rows and publishes them. Consumers deduplicate by event ID.

```mermaid
flowchart LR
 A[Order API] --> T[One DB transaction]
 T --> O[(Orders table)]
 T --> X[(Outbox table)]
 X --> P[Outbox publisher]
 P --> B[(Message broker)]
 B --> C[Consumers]
```

The publisher may publish an event more than once if it crashes after publish but before marking the outbox row sent. Consumers still need idempotency.

## 5. Inbox and deduplication

A consumer can store processed event IDs in an inbox table and apply its state change in the same transaction. This makes repeated delivery safe within the database boundary.

## 6. Interview questions

1. Why not use one DB transaction across microservices? Independent databases and services do not share one local transaction manager; network failures and long transactions make it costly.
2. 2PC vs Saga? Atomic distributed commit vs sequence of local transactions with compensations.
3. Is compensation rollback? No; it is a new action that semantically counteracts a prior action where possible.
4. What does outbox solve? Atomic persistence of business state and event intent.
5. Does outbox eliminate duplicates? No; publisher/consumer must handle duplicates.
6. Why idempotent consumer? At-least-once delivery and crash ambiguity create repeated events.

## 7. Exercise and answer

Payment succeeds but inventory reservation fails. **Answer:** define a saga state machine, issue refund/void payment as compensation, mark order failed/pending reconciliation, and make all commands idempotent. For financial operations, use a ledger and reconciliation rather than assuming compensation always succeeds.

## Further reading
- [Microservices.io — Saga pattern](https://microservices.io/patterns/data/saga.html)
- [Microservices.io — Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [PostgreSQL transaction documentation](https://www.postgresql.org/docs/current/tutorial-transactions.html)
