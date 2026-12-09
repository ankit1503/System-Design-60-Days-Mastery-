# Day 30 — Event-Driven Architecture, CQRS and Event Sourcing

**Learning outcome:** Explain the architecture pattern, its guarantees, trade-offs, operational risks and interview use cases.

## 1. Commands and events

A command asks a system to do something (ReserveInventory). An event states that something happened (InventoryReserved). Commands can be rejected; events are facts and should be immutable.

Event-driven architecture connects producers and consumers through events. It reduces direct temporal coupling but introduces eventual consistency, schema evolution, duplicate delivery and tracing complexity.

## 2. CQRS

Command Query Responsibility Segregation separates the write model (commands/invariants) from read models optimized for queries. A command updates authoritative state and publishes events; projectors update one or more read models.

CQRS is useful when read and write workloads or data shapes differ significantly. It is unnecessary complexity for simple CRUD applications.

## 3. Event sourcing

Event sourcing stores state changes as an append-only event history; current state is derived by replaying events or loading snapshots plus later events. It provides audit/history and replay, but needs event versioning, snapshots, projections, retention and correction policies.

Do not confuse event sourcing with merely publishing domain events from a database-backed application.

## 4. Example: bank account

Events:
- AccountOpened
- MoneyDeposited
- MoneyWithdrawn

Current balance is a projection of the event stream. Enforce business invariants before appending events. Corrections should be compensating events, not silently editing history.

## 5. Architecture

```mermaid
flowchart LR
 C[Command API] --> W[Write model]
 W --> E[(Event store / broker)]
 E --> P1[Balance projector]
 E --> P2[Audit projector]
 P1 --> R1[(Balance read DB)]
 P2 --> R2[(Audit search index)]
 Q[Query API] --> R1
 Q --> R2
```

## 6. Interview questions

1. CQRS vs event sourcing? CQRS separates read/write models; event sourcing stores state changes as events. They can be used independently.
2. Why projections lag? Events are processed asynchronously.
3. How rebuild projection? Replay retained events with version-aware projector, ideally into a new read model then swap.
4. How handle event schema evolution? Version events, use tolerant readers/upcasters and preserve historical interpretation.
5. When not use event sourcing? Simple CRUD with no audit/replay need; event history adds substantial complexity.

## 7. Exercise and answer

Design order history with current order view and audit timeline. **Answer:** a conventional DB plus outbox/domain events may be sufficient. Use CQRS if read shape/scale differs; event sourcing only if authoritative event history and replay justify it.

## Further reading
- [Martin Fowler — Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Microsoft CQRS pattern](https://learn.microsoft.com/azure/architecture/patterns/cqrs)
- [Martin Fowler — Event-Driven Architecture](https://martinfowler.com/articles/201701-event-driven.html)
