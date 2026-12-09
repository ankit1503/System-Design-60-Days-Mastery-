# Day 16 — Sharding, Partitioning, Consistent Hashing and Hot Keys

**Learning outcome:** Understand the storage model, reason from access patterns, calculate the relevant trade-offs and explain the design in an interview.

## 1. Partitioning vs sharding

Partitioning splits a dataset into smaller pieces. Horizontal partitioning divides rows; vertical partitioning divides columns or tables. Sharding commonly means horizontal partitions distributed across multiple database nodes.

Benefits include more storage capacity and parallel throughput. Costs include routing, rebalancing, cross-shard queries, global uniqueness, distributed transactions and operational complexity.

## 2. Partition-key selection

A good key:
- distributes data and request load;
- matches common query patterns;
- avoids too many cross-partition operations;
- remains stable;
- does not expose sensitive information.

Bad example: shard all orders by a single constant tenant ID when one tenant dominates traffic. Good key choice depends on the actual access pattern and workload distribution.

## 3. Strategies

- Range partitioning: nearby key ranges live together; good for range scans but can create hot newest partitions.
- Hash partitioning: hash key to partition; spreads uniform keys but makes range queries harder.
- Directory-based: lookup service maps keys to shards; flexible but introduces a routing dependency.
- Consistent hashing: keys and nodes map to a ring; adding/removing nodes moves only a subset of keys. Virtual nodes improve distribution.

## 4. Hot keys and hot partitions

A celebrity user, popular product or global counter can receive disproportionate traffic. Adding more shards does not help if all traffic maps to one shard.

Mitigations:
- cache hot reads;
- split/replicate hot keys;
- add random suffix buckets for write-heavy counters and aggregate later;
- use dedicated partitions for large tenants;
- rate-limit abusive clients;
- redesign access patterns.

## 5. Rebalancing

Moving partitions requires data copy, dual writes or change capture, cutover and cleanup. Ensure writes are not lost during migration. Monitor per-shard bytes, QPS, CPU, latency and skew.

## 6. Interview questions

- What makes a good shard key? High cardinality, even distribution and query locality.
- Range vs hash? Range supports ordered scans but can hotspot; hash spreads uniform traffic but harms range locality.
- Why virtual nodes? Better balance and smoother rebalancing.
- How solve hot key? Cache, split key, replicate reads, shard counters or isolate tenant.
- What is cross-shard transaction cost? Coordination, latency and failure complexity.

## 7. Exercise with answer

An event table is sharded by event date. Current-day writes overload one shard. **Answer:** time-only range partitioning concentrates all current writes. Consider hash subpartitioning within time buckets, distribute producers, and maintain a query strategy for time ranges. Monitor skew and retention lifecycle.

## Further reading
- [Dynamo paper](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html)
- [Cassandra data modeling](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/intro.html)
- *Designing Data-Intensive Applications*, partitioning chapter.
