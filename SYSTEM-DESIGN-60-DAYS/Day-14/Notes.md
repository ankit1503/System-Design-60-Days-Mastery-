# Day 14 — ACID Transactions, Isolation Levels and Concurrency Control

**Learning outcome:** Understand the storage model, reason from access patterns, calculate the relevant trade-offs and explain the design in an interview.

## 1. Why transactions matter

A transaction groups operations into one logical unit. A bank transfer must debit one account and credit another; exposing only one side violates the business invariant.

ACID:
- **Atomicity:** all transaction effects commit or none do.
- **Consistency:** committed transactions preserve declared invariants.
- **Isolation:** concurrent transactions behave according to the selected isolation guarantee.
- **Durability:** committed data survives failures within the database's guarantee.

ACID does not automatically make every application invariant correct; constraints and transaction boundaries must be designed.

## 2. Example transfer

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

In practice validate sufficient funds, use constraints, check affected rows and handle concurrent transfers safely. Never perform a network call to a payment provider while holding a database transaction open unless the design explicitly accepts the lock duration and failure behavior.

## 3. Isolation anomalies

- Dirty read: read uncommitted data from another transaction.
- Non-repeatable read: same row read twice gives different committed values.
- Phantom: repeating a predicate query sees new/deleted matching rows.
- Lost update: concurrent writes overwrite each other.
- Write skew: transactions read overlapping state and update different rows, jointly violating an invariant.

Isolation level names differ somewhat by database implementation. Understand the actual engine semantics, not only the label.

## 4. Common isolation levels

- Read uncommitted: may permit dirty reads in systems that implement it.
- Read committed: each statement sees committed data as of its snapshot; repeated statements may differ.
- Repeatable read: repeated reads are stable according to engine semantics; some systems still permit anomalies such as write skew.
- Serializable: outcome is equivalent to some serial order; may use locks or serialization validation and may abort transactions that must be retried.

MVCC (multi-version concurrency control) keeps versions so readers can often proceed without blocking writers. It does not remove all contention or serialization conflicts.

## 5. Optimistic vs pessimistic concurrency

Optimistic concurrency reads a version and updates only if it has not changed:
`UPDATE inventory SET quantity=quantity-1, version=version+1 WHERE sku=? AND version=? AND quantity>0`
Check affected rows. Pessimistic concurrency locks rows before changing them. Choose based on contention and correctness needs.

## 6. Interview questions

- ACID meaning? Atomicity, consistency, isolation and durability.
- Why use serializable? Protect invariants from concurrency anomalies, at possible cost of aborts/throughput.
- What is MVCC? Multi-version storage allowing snapshots and reducing reader/writer blocking.
- How prevent lost updates? Atomic conditional updates, row locks, version checks or serializable transactions.
- Why keep transactions short? Reduce lock duration, contention and deadlock probability.

## 7. Exercise and solution

Two customers buy the last item. **Solution:** perform an atomic conditional decrement (quantity > 0) and check exactly one row was updated; or lock the inventory row within a transaction. Do not read quantity in application code and later write a stale value.

## Further reading
- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- *Designing Data-Intensive Applications*, transactions chapter.
