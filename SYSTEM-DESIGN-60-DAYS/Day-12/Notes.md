# Day 12 — SQL vs NoSQL and Data Modeling

**Learning outcome:** Understand the storage model, reason from access patterns, calculate the relevant trade-offs and explain the design in an interview.

## 1. Start from access patterns

A database is not chosen because a technology is popular. First list the operations the application must perform, their read/write volume, consistency needs, data size, retention and relationships. Then choose a data model that makes those operations correct and affordable.

## 2. Relational databases

Relational databases store data in tables with rows and columns. Primary keys identify rows; foreign keys represent relationships; constraints protect invariants. SQL supports joins, transactions, aggregations and a declarative query language.

Example schema:
```sql
CREATE TABLE customers (
  customer_id BIGINT PRIMARY KEY,
  email TEXT NOT NULL UNIQUE
);
CREATE TABLE orders (
  order_id BIGINT PRIMARY KEY,
  customer_id BIGINT NOT NULL REFERENCES customers(customer_id),
  status TEXT NOT NULL,
  created_at TIMESTAMP NOT NULL
);
CREATE INDEX orders_customer_created
  ON orders(customer_id, created_at DESC);
```

Use relational storage when constraints, transactions, joins and structured relationships matter. Normalization reduces duplicated facts and update anomalies. Denormalization may improve read performance but requires a strategy for keeping duplicated data consistent.

## 3. NoSQL data models

- **Key-value:** lookup by key; useful for sessions, cache and simple profiles.
- **Document:** JSON-like documents; useful when entities are aggregate-shaped and queried by document fields.
- **Wide-column / column-family:** partition-key-oriented rows and sparse columns; useful for large distributed workloads with known access patterns.
- **Graph:** nodes and edges; useful for traversing relationships such as social connections or recommendations.

NoSQL does not mean “no schema” or “automatically scalable.” Each system has a data model, query model and operational trade-offs.

## 4. Modeling rules

1. Identify aggregate boundaries and invariants.
2. List the top queries before designing tables/documents.
3. Decide which data must update atomically.
4. Choose partition keys that distribute workload and match queries.
5. Plan for uniqueness, secondary indexes, migrations and deletion.
6. Document where denormalized copies are updated.

## 5. Example: shopping cart

A relational cart can use `carts` and `cart_items` tables with constraints and transactions. A document cart can store item arrays in one document if the item count is bounded and whole-cart updates are common. A key-value cart can work when the key is user ID and the application mostly loads/saves the whole cart. The right choice depends on update concurrency, query patterns and consistency requirements.

## 6. Interview questions

- When choose SQL? Strong relational integrity, joins, transactions and flexible queries.
- When choose document store? Aggregate-shaped records with flexible fields and known query patterns.
- Why normalize? Reduce duplicated facts and anomalies.
- Why denormalize? Reduce joins/read cost when duplication is manageable.
- Is NoSQL schema-less? No; schema may be enforced by application or database and still needs evolution.
- What is a partition key? The value used to route related records to a partition; poor choice creates hot partitions.

## 7. Exercise with answer

Design storage for users, orders, product catalog and session cache. **Answer:** relational DB is a strong default for users/orders and transactional invariants; product catalog may use relational or document model depending on attribute variability/search; sessions can use a key-value store with TTL. Do not force all data into one database if access patterns differ.

## Further reading
- [PostgreSQL documentation](https://www.postgresql.org/docs/current/)
- [MongoDB data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [Apache Cassandra data modeling](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/intro.html)
- Martin Kleppmann, *Designing Data-Intensive Applications*, data models and storage chapters.
