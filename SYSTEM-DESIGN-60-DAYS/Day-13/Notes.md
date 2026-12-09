# Day 13 — Indexing: B-trees, LSM Trees and Query Optimization

**Learning outcome:** Understand the storage model, reason from access patterns, calculate the relevant trade-offs and explain the design in an interview.

## 1. Why indexes exist

Without an index, a database may scan many rows to find a small result. An index is an auxiliary data structure that maps search keys to row locations or data. It speeds reads but costs storage and adds work to inserts, updates and deletes.

## 2. B-tree family

B-tree indexes keep keys ordered and balanced, allowing search, insertion, deletion and range scans in logarithmic time. Database pages are sized to reduce disk I/O; high fan-out keeps tree height small. B-trees are useful for equality and range queries, ordering and composite indexes.

Composite index `(customer_id, created_at)` often supports:
`WHERE customer_id = ? ORDER BY created_at DESC`
but may not efficiently support a query filtering only by `created_at`. Column order matters.

## 3. LSM trees

Log-Structured Merge trees buffer writes in memory, flush sorted files to disk and compact them over time. They can provide high write throughput but introduce read amplification, write amplification and compaction cost. Bloom filters can reduce unnecessary disk lookups.

B-tree vs LSM is a workload trade-off, not a simple winner:
- B-tree: in-place page updates, strong general-purpose range behavior.
- LSM: sequential writes and compaction; common in write-heavy key-value/wide-column stores.

## 4. Index types and costs

- Primary/clustered index: organizes or identifies the main row storage depending on engine.
- Secondary index: separate lookup structure.
- Composite index: multiple columns in defined order.
- Covering index: contains enough columns to satisfy query without fetching base row.
- Unique index: enforces uniqueness.
- Partial/filtered index: indexes only rows meeting a predicate where supported.

Every index increases storage and write maintenance. Too many indexes can slow writes and complicate migrations.

## 5. Query optimization workflow

1. Capture the real slow query and parameters.
2. Inspect execution plan (`EXPLAIN` / `EXPLAIN ANALYZE`).
3. Check rows estimated vs actual, scans, joins, sorts and I/O.
4. Verify statistics are current.
5. Add/change an index only if the plan and workload justify it.
6. Measure read latency and write overhead after the change.

## 6. Worked example

Query:
```sql
SELECT order_id, created_at, status
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```
An index on `(customer_id, created_at DESC)` can locate the customer's newest orders and stop after 20 rows. An index on `status` alone is unlikely to help this access pattern.

## 7. Interview questions

- Why does an index speed reads but slow writes? It avoids scans but must be updated on mutations.
- B-tree vs LSM? B-tree supports ordered/range reads with page updates; LSM batches writes and compacts sorted runs.
- What is a covering index? An index containing all columns needed by a query.
- Why can a query ignore an index? Low selectivity, type/collation mismatch, stale statistics, expression mismatch or planner cost.
- What is write amplification? More physical bytes written than logical application bytes due to index maintenance/compaction.

## 8. Exercise and solution

A query filters by tenant_id, then sorts by created_at and returns 50 rows. Candidate index: `(tenant_id, created_at DESC)`. **Solution:** likely a good candidate because it matches equality filter then ordering; verify with execution plan and write-load benchmark. If query also filters status, test whether `(tenant_id,status,created_at)` is better for actual selectivity and other queries.

## Further reading
- [PostgreSQL indexes](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [RocksDB overview](https://github.com/facebook/rocksdb/wiki)
- *Designing Data-Intensive Applications*, storage and retrieval chapter.
