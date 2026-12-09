# Core Concepts — System Design Reference

## Latency, throughput and concurrency
Latency is elapsed time for an operation; report p50/p95/p99 because averages hide tail behaviour. Throughput is completed work per unit time. Concurrency is work in flight. Little's Law: L = λW. At 200 requests/s and 0.25 s average time in system, average in-flight work is about 50. Beyond saturation, extra concurrency can increase queueing and tail latency.

## Availability, reliability and durability
Availability measures successful service time/requests. Reliability is broader: correct behaviour over time. Durability asks whether acknowledged data survives failures.
| Availability | Downtime/year (365 days) |
|---|---:|
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.99% | 52.6 minutes |
| 99.999% | 5.26 minutes |
Define the measurement window and what counts as success.

## Load balancing
Distributes requests across healthy backends. Strategies include round robin, weighted round robin, least connections, consistent hashing and latency-aware routing. Health checks distinguish alive from ready. A load balancer does not make local in-memory session state safe to scale.

## Database indexes
An index locates rows without scanning the entire table. B-trees support equality/range queries. Composite index order matters: (tenant_id, created_at) supports tenant filtering and time ordering, but not every query on created_at alone. Indexes consume storage and increase write cost. Validate with query plans and realistic data.

## Replication
Synchronous replication waits for configured acknowledgements, improving durability/consistency at a latency and availability cost. Asynchronous replication acknowledges before replicas catch up, reducing latency but creating a lag/data-loss window during failover. Leader/follower simplifies writes but requires failover and read-staleness policies. Quorum arithmetic alone does not guarantee linearizability without protocol assumptions.

## Partitioning and sharding
Sharding distributes rows across machines. A good key distributes load and aligns with queries; a bad key creates hot partitions. Resharding needs a migration plan: change capture/dual writes, backfill, validation, cutover and rollback. Sharding complicates joins, transactions, uniqueness and operations; do not do it before a measured need.

## Consistency models
- Linearizable: operations appear atomic in one global order consistent with real-time order.
- Sequential: all nodes observe the same order, not necessarily real-time order.
- Causal: causally related operations preserve order.
- Eventual: replicas converge if updates stop; reads may be stale.
- Read-your-writes: a client sees its own successful writes.
Choose per operation. Profiles may tolerate stale reads; inventory reservations and financial balances need stronger correctness controls.

## CAP and PACELC
CAP concerns a network partition: a distributed system cannot guarantee both linearizable consistency and availability for every request during the partition. It does not mean every system permanently picks two letters. PACELC adds that without a partition, systems still trade latency against consistency. Specify the operation and failure scenario.

## Cache patterns
Cache-aside: application checks cache, reads DB on miss, then populates. Read-through: cache loads from origin. Write-through: coordinated cache and backing-store write. Write-behind: acknowledge cache then persist asynchronously, risking loss for critical data. TTL bounds staleness but does not ensure immediate invalidation. Prevent stampedes with request coalescing, jittered TTLs, stale-while-revalidate and bounded refresh.

## Queues and event logs
A queue decouples producers/consumers; a retained log supports replay and ordered records per partition. Consumer groups divide partitions. Ordering is generally per partition, not global. At-least-once delivery permits duplicates, so consumers should be idempotent. Exactly-once claims are scoped to a defined processing/transaction boundary, not automatically every external side effect.

## Timeouts, retries and idempotency
A timeout limits caller wait; it does not prove the server did not execute. Retrying non-idempotent operations can duplicate side effects. Store idempotency keys with request state/result and enforce uniqueness. Use bounded exponential backoff with jitter; retry only transient failures and budget retries across service hops to avoid retry storms.

## Rate limiting
Token bucket refills tokens at a rate up to capacity; requests consume tokens. It permits bursts while bounding long-term rate. Leaky bucket smooths output. Fixed windows are simple but allow boundary bursts. Sliding logs are accurate but memory-heavy; sliding counters approximate. Distributed enforcement needs atomic shared state or deliberately allocated local quotas.

## Circuit breakers, bulkheads and backpressure
Circuit breakers stop calls to unhealthy dependencies after a threshold and later probe recovery. Bulkheads isolate resource pools. Backpressure prevents unbounded queues when downstream capacity is lower than arrival rate: bound queues, slow producers, reject low-priority work or shed load. None replaces timeouts or observability.

## CDN and object storage
CDNs cache content near users; cacheability depends on URL, headers, authorization and invalidation. Object storage suits large blobs; databases store metadata/references. Signed upload URLs keep large payloads off application servers. Validate ownership, content, size and policy.

## Observability
Metrics are numeric time series; logs are contextual event records; traces show spans across service boundaries. Use correlation IDs. Avoid unbounded high-cardinality metric labels. Define SLI/SLO and alert on user-visible symptoms.

## Disaster recovery
RPO is acceptable data loss measured in time. RTO is target time to restore service. Backups are not proven until restore-tested. Replication is not a backup: accidental deletion/corruption can replicate. Test failover, routing, dependencies and data consistency.

## Security baseline
Authenticate identity and authorize each action against resource ownership and tenant boundaries. Apply least privilege, encryption in transit/at rest, managed secrets, input validation, audit logs, key rotation and abuse controls. Do not log passwords, tokens or sensitive payloads. Threat-model trust boundaries and admin operations.

## Microservices vs monolith
Microservices enable independent deployment/scaling and team boundaries but add network failures, distributed data, observability and operational complexity. A modular monolith is often a better starting point. Split when independent scaling, ownership, deployment cadence or fault isolation provides a concrete benefit.

## Fanout
Fanout-on-write precomputes recipient feeds: fast reads, expensive writes for high-follower accounts. Fanout-on-read computes at query time: cheap writes, potentially slower reads. Hybrid systems handle celebrity accounts differently. Measure follower distribution, freshness and read/write ratio.

## Geospatial systems
Use a geospatial index/cell system (geohash, S2, H3, R-tree) to shortlist nearby candidates, then calculate exact distance and apply filters. Cell size, boundary neighbours, density and moving-object update rate matter.

## Search architecture
Ingestion: source DB → change/event stream → indexer → search index. Query: parse → retrieve → rank → authorize/filter → respond. Search indexes are derived data and may lag. Plan reindexing, schema evolution, deletes and backfills.

## Payments and inventory
Model immutable ledger entries, idempotency keys, provider references, state transitions and reconciliation. Inventory needs atomic conditional updates or reservation records with expiry. A Saga coordinates steps; compensations are business operations, not magical rollback.

## ML inference and RAG
Inference path: API/auth → routing → preprocessing → model server → postprocessing. Track model version, feature freshness, latency, throughput, accelerator utilization, quality and drift. Use canary/shadow rollout, fallback, admission control and privacy-aware logging. RAG requires separate evaluation of retrieval, answer quality, grounding, latency and cost.
