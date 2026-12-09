# System Design — Definitive 60-Day Textbook Syllabus

This is the canonical day-by-day order for the repository. Every day is a separate chapter at `Day-XX/Notes.md`; do not treat this as a replacement for those chapters. The aim is textbook depth: first principles, mental models, equations, worked examples, architecture/sequence diagrams, code labs, failure analysis, interview answers, exercises with solutions and primary references.

## Learning contract
- Assume no prior system-design knowledge; define every term before using it.
- Explain not only *what* a component does, but *why* it exists, when it is inappropriate, and what fails when it is misused.
- Every quantitative claim must show assumptions, units and a worked calculation.
- Every architecture must show data ownership, request/event flow, trust boundaries, sync/async edges and failure behavior.
- Every chapter must include runnable or reproducible practical work, tests and a worked answer key.
- Distinguish general distributed-systems guarantees from vendor-specific product behavior. Verify product details in official documentation.

## 60-day syllabus
### Day 01 — System design foundations and interview method

**Topics:** What a system is; requirements vs constraints; functional vs non-functional requirements; users, APIs, data, components and failure domains; top-down design; scope control; communicating assumptions.

**Practical outcome:** Draw a URL shortener at 100 users before scaling it. Deliverable: requirements, assumptions, API sketch and first architecture.

[Open Day 01 chapter](Day-01/Notes.md)

### Day 02 — Scalability: vertical, horizontal and stateless services

**Topics:** Scale-up vs scale-out; limits of a single machine; stateless application tiers; session storage; shared-nothing design; stateful dependencies; elasticity; bottleneck migration; scale and cost.

**Practical outcome:** Turn a single-node web app into 3 stateless instances behind a load balancer. Explain where sessions and uploads live.

[Open Day 02 chapter](Day-02/Notes.md)

### Day 03 — Latency, throughput, availability and reliability

**Topics:** Latency vs service time vs queueing; throughput vs offered load; concurrency; percentiles; utilization and saturation; availability vs reliability; error budgets; Little's Law; tail latency.

**Practical outcome:** Measure p50/p95/p99, calculate concurrency, and diagnose a service with low CPU but high p99.

[Open Day 03 chapter](Day-03/Notes.md)

### Day 04 — Back-of-the-envelope estimation

**Topics:** DAU/MAU, requests per user, average/peak QPS, read/write ratio, payload size, storage growth, replication factor, retention, bandwidth, cache hit rate and capacity headroom.

**Practical outcome:** Estimate a photo-sharing product for 10M DAU; show formulas, units, assumptions and a 3-year storage forecast.

[Open Day 04 chapter](Day-04/Notes.md)

### Day 05 — Networking foundations: IP, ports, TCP and UDP

**Topics:** Network layers; IP addressing and routing; ports and sockets; TCP handshake, flow control, congestion control and retransmission; UDP datagrams; packet loss; MTU; TLS placement; QUIC overview.

**Practical outcome:** Trace a mobile app request from DNS lookup to TCP connection and server response; compare TCP and UDP use cases.

[Open Day 05 chapter](Day-05/Notes.md)

### Day 06 — DNS, HTTP/HTTPS and TLS

**Topics:** DNS resolution, caching, TTL and records; HTTP request/response; methods and status codes; headers; keep-alive; HTTP/1.1, HTTP/2 and HTTP/3; TLS handshake, certificates and HTTPS.

**Practical outcome:** Trace a browser request to an HTTPS website; inspect DNS, certificate and HTTP headers.

[Open Day 06 chapter](Day-06/Notes.md)

### Day 07 — API design: REST, GraphQL and gRPC

**Topics:** Resource modeling; REST constraints and HTTP semantics; idempotent methods; pagination; versioning; GraphQL schema/resolvers and N+1; Protocol Buffers; gRPC unary and streaming; compatibility and deadlines.

**Practical outcome:** Design product APIs in REST and gRPC; explain when GraphQL composition is worth its complexity.

[Open Day 07 chapter](Day-07/Notes.md)

### Day 08 — Real-time communication: WebSockets, long polling and SSE

**Topics:** Full-duplex vs server-to-client; connection lifecycle; heartbeats; reconnect and resume; ordering; presence; fan-out; backpressure; proxy timeouts; mobile network changes.

**Practical outcome:** Build a small live notification endpoint with SSE and compare it with WebSocket and long polling.

[Open Day 08 chapter](Day-08/Notes.md)

### Day 09 — CDNs, forward proxies and reverse proxies

**Topics:** Caching at the edge; origin shielding; cache keys; TTL and purge; TLS termination; proxy routing; anonymity/egress proxies; reverse proxy responsibilities; cache-control and stale content.

**Practical outcome:** Design image delivery globally; explain cache hit/miss, invalidation and origin protection.

[Open Day 09 chapter](Day-09/Notes.md)

### Day 10 — Load balancing and service discovery

**Topics:** L4 vs L7; round robin, weighted round robin, least connections, least response time, random and consistent hashing; health checks; sticky sessions; DNS/service registry; client-side vs server-side discovery.

**Practical outcome:** Route traffic across three zones; handle unhealthy nodes and explain why consistent hashing helps stateful caches.

[Open Day 10 chapter](Day-10/Notes.md)

### Day 11 — API gateways and rate limiting

**Topics:** Gateway routing/authentication/aggregation; BFF; quotas; token bucket, leaky bucket, fixed window, sliding log and sliding window counter; distributed counters; per-user/IP/tenant limits; fairness and 429 behavior.

**Practical outcome:** Implement a token bucket and compare burst behavior with leaky bucket and sliding window.

[Open Day 11 chapter](Day-11/Notes.md)

### Day 12 — SQL vs NoSQL and data modeling

**Topics:** Relational model, constraints and joins; key-value, document, wide-column and graph models; access-pattern-first design; schema flexibility; transactions; choosing storage by query and invariant.

**Practical outcome:** Model orders in SQL and a product catalog in a document store; justify each choice.

[Open Day 12 chapter](Day-12/Notes.md)

### Day 13 — Indexes and storage engines: B-tree and LSM tree

**Topics:** Index structures; clustered and secondary indexes; composite and covering indexes; selectivity; write amplification; read amplification; compaction; bloom filters; query plans; index maintenance.

**Practical outcome:** Inspect query plans, add a composite index and explain B-tree vs LSM trade-offs.

[Open Day 13 chapter](Day-13/Notes.md)

### Day 14 — ACID transactions and isolation levels

**Topics:** Atomicity, consistency, isolation, durability; dirty reads, non-repeatable reads, phantom reads, lost updates, write skew; read committed, repeatable read, serializable; MVCC; optimistic and pessimistic concurrency.

**Practical outcome:** Reproduce a lost update with two transactions and fix it using a safe isolation/locking strategy.

[Open Day 14 chapter](Day-14/Notes.md)

### Day 15 — Replication: leader-follower, multi-leader and leaderless

**Topics:** Replication lag; sync vs async; read replicas; failover; write conflicts; quorum reads/writes; R/W/N; hinted handoff; read repair; anti-entropy; consistency guarantees.

**Practical outcome:** Design read scaling for a profile service and analyze stale reads after a write.

[Open Day 15 chapter](Day-15/Notes.md)

### Day 16 — Sharding, partitioning and hot keys

**Topics:** Horizontal vs vertical partitioning; range/hash partitioning; consistent hashing and virtual nodes; rebalancing; shard keys; cross-shard queries/transactions; hot partitions and celebrity keys.

**Practical outcome:** Shard a growing events table; detect a hot tenant and redesign the key distribution.

[Open Day 16 chapter](Day-16/Notes.md)

### Day 17 — Specialized storage: search, time-series and object storage

**Topics:** Inverted indexes, analyzers, tokenization and relevance; Elasticsearch indexing; time-series labels, retention and downsampling; blob/object storage, metadata, multipart upload and lifecycle policies.

**Practical outcome:** Choose a database for product search, telemetry and large video files; explain why one store is not ideal for all.

[Open Day 17 chapter](Day-17/Notes.md)

### Day 18 — Caching strategies and cache-aside

**Topics:** Why cache; cache-aside/read-through/write-through/write-back/write-around; cache ownership; TTL; cache key design; read/write paths; cache consistency; stale reads and source of truth.

**Practical outcome:** Add cache-aside to a product API and measure database load reduction.

[Open Day 18 chapter](Day-18/Notes.md)

### Day 19 — Cache eviction and invalidation problems

**Topics:** LRU, LFU, FIFO, TTL and admission; invalidation on write; versioned keys; cache stampede/thundering herd; request coalescing; cache penetration; negative caching; stale-while-revalidate.

**Practical outcome:** Simulate a hot-key expiry storm and implement TTL jitter and single-flight refresh.

[Open Day 19 chapter](Day-19/Notes.md)

### Day 20 — Redis, Memcached and CDN caching in production

**Topics:** Redis data structures and persistence; Memcached characteristics; replication and clustering; cache memory sizing; eviction policies; hot keys; CDN cache-control; private/public cache; purge and invalidation.

**Practical outcome:** Choose Redis vs Memcached for sessions, counters and object metadata; define failure fallback.

[Open Day 20 chapter](Day-20/Notes.md)

### Day 21 — Messaging: queues, pub/sub and event streaming

**Topics:** Queue vs pub/sub vs log; Kafka topics/partitions/consumer groups; RabbitMQ exchanges/routing; SQS visibility timeout; ordering; retention; replay; broker selection; producer/consumer responsibilities.

**Practical outcome:** Design order-created events with separate email and analytics consumers.

[Open Day 21 chapter](Day-21/Notes.md)

### Day 22 — Delivery semantics and idempotent consumers

**Topics:** At-most-once, at-least-once and effectively-once business effects; acknowledgements; offsets; deduplication; idempotency keys; transactional outbox/inbox; poison messages; retries and replay.

**Practical outcome:** Build a consumer that safely handles duplicate payment events.

[Open Day 22 chapter](Day-22/Notes.md)

### Day 23 — Dead-letter queues, backpressure and batch vs stream

**Topics:** DLQ routing and redrive; retry policies; poison pills; queue depth and age; backpressure; bounded queues; load shedding; micro-batching; stream windows; event time vs processing time; watermarks.

**Practical outcome:** Handle a consumer outage for 30 minutes without unbounded memory or silent data loss.

[Open Day 23 chapter](Day-23/Notes.md)

### Day 24 — Consensus: Paxos, Raft and replicated logs

**Topics:** Agreement vs leader election; safety and liveness; terms/epochs; majority quorum; leader election; log replication; commit index; membership changes; failure assumptions; when consensus is needed.

**Practical outcome:** Walk through a 5-node Raft election and a leader failure during log replication.

[Open Day 24 chapter](Day-24/Notes.md)

### Day 25 — Leader election, distributed locks and quorum

**Topics:** Leases vs locks; fencing tokens; lock expiry; split brain; quorum intersection; read/write quorum; stale owners; ZooKeeper/etcd coordination concepts; avoiding locks where possible.

**Practical outcome:** Design a scheduled settlement worker with lease, fencing token and idempotent writes.

[Open Day 25 chapter](Day-25/Notes.md)

### Day 26 — Clocks, ordering, gossip and heartbeats

**Topics:** Wall clocks and clock skew; monotonic clocks; Lamport clocks; vector clocks; happened-before; total vs causal ordering; gossip membership; failure detectors; heartbeats; false positives; split brain.

**Practical outcome:** Explain why timestamps do not establish causality; trace vector clocks for concurrent edits.

[Open Day 26 chapter](Day-26/Notes.md)

### Day 27 — Distributed transactions: 2PC, Saga and outbox

**Topics:** Atomic commit; coordinator/participant; blocking in 2PC; saga orchestration/choreography; compensating actions; eventual consistency; transactional outbox; CDC; inbox and dedupe.

**Practical outcome:** Design checkout across order, inventory and payment services; handle payment success with inventory failure.

[Open Day 27 chapter](Day-27/Notes.md)

### Day 28 — CAP, PACELC and consistency models

**Topics:** CAP under network partition; PACELC latency/consistency trade-off; linearizability/strong consistency; sequential consistency; causal consistency; read-your-writes; monotonic reads; eventual consistency; consistency per operation.

**Practical outcome:** Compare a bank balance, social like count and shopping cart; choose a consistency model for each.

[Open Day 28 chapter](Day-28/Notes.md)

### Day 29 — Monolith vs microservices

**Topics:** Modular monolith; service boundaries; domain-driven design; data ownership; synchronous calls; deployment independence; organizational cost; distributed monolith failure modes; migration strategies.

**Practical outcome:** Split a monolith only where a clear scaling, ownership or release boundary exists.

[Open Day 29 chapter](Day-29/Notes.md)

### Day 30 — Event-driven architecture, CQRS and event sourcing

**Topics:** Commands vs events; event contracts; choreography; CQRS read/write models; projections; event sourcing; schema evolution; replay; snapshots; auditability and complexity.

**Practical outcome:** Model account transfers as events and build a read projection for account history.

[Open Day 30 chapter](Day-30/Notes.md)

### Day 31 — Resilience patterns: timeout, retry, circuit breaker and bulkhead

**Topics:** Deadlines; exponential backoff and jitter; retry budgets; retry storms; circuit states; isolation pools; fallback; graceful degradation; load shedding; hedged requests and safe use.

**Practical outcome:** Protect checkout from a slow recommendation service without cascading failure.

[Open Day 31 chapter](Day-31/Notes.md)

### Day 32 — Sidecars and service mesh

**Topics:** Sidecar proxy; control plane/data plane; mTLS; traffic policy; retries/timeouts; telemetry; service identity; mesh overhead; when a library or gateway is simpler.

**Practical outcome:** Trace a request through a service mesh and identify which policies belong at app vs proxy.

[Open Day 32 chapter](Day-32/Notes.md)

### Day 33 — Redundancy, failover and multi-region design

**Topics:** N+1 redundancy; active-passive vs active-active; health checks; failover detection; replication lag; regional routing; data locality; quorum placement; failback and split brain prevention.

**Practical outcome:** Design a two-region service and explain what happens during a region isolation.

[Open Day 33 chapter](Day-33/Notes.md)

### Day 34 — Disaster recovery, backups, RPO and RTO

**Topics:** Backup types; point-in-time recovery; immutable/offsite backups; restore drills; RPO/RTO; runbooks; dependency recovery order; regional disaster; data corruption; recovery testing.

**Practical outcome:** Write a DR plan for a payment database with explicit RPO/RTO and a tested restore procedure.

[Open Day 34 chapter](Day-34/Notes.md)

### Day 35 — Observability: metrics, logs, traces and alerting

**Topics:** Golden signals; RED and USE methods; structured logs; correlation IDs; distributed tracing; span context; cardinality; dashboards; alert fatigue; symptom vs cause; SLI instrumentation.

**Practical outcome:** Instrument a request across gateway, API, cache and DB; diagnose a p99 regression from traces.

[Open Day 35 chapter](Day-35/Notes.md)

### Day 36 — SLI, SLO, SLA and error budgets

**Topics:** Service indicators; objectives and windows; availability math; latency objectives; error budget; burn rates; customer contracts; internal vs external commitments; multi-window alerting.

**Practical outcome:** Calculate allowed downtime for a monthly SLO and decide when to pause risky releases.

[Open Day 36 chapter](Day-36/Notes.md)

### Day 37 — Deployment strategies, containers and Kubernetes

**Topics:** Immutable artifacts; rolling, blue-green and canary deployments; health/readiness/liveness; rollback; containers and images; orchestration; pods, deployments, services, ingress, autoscaling and disruption budgets.

**Practical outcome:** Deploy a small stateless service with readiness probes and a canary rollout.

[Open Day 37 chapter](Day-37/Notes.md)

### Day 38 — Authentication, authorization, OAuth2, JWT and sessions

**Topics:** Identity vs permissions; session cookies; access/refresh tokens; OAuth2 roles and flows; OpenID Connect; JWT claims/signatures/expiry; revocation; RBAC/ABAC; service identity; CSRF.

**Practical outcome:** Design browser and mobile login with short-lived access tokens and safe refresh-token rotation.

[Open Day 38 chapter](Day-38/Notes.md)

### Day 39 — Encryption, TLS, DDoS and input validation

**Topics:** Encryption at rest/in transit; TLS handshake and certificate validation; key management/rotation; hashing vs encryption; WAF; DDoS layers; rate limiting; validation and canonicalization; injection; secrets management.

**Practical outcome:** Threat-model a public upload API and define transport, storage and abuse protections.

[Open Day 39 chapter](Day-39/Notes.md)

### Day 40 — Probabilistic data structures

**Topics:** Bloom filter false positives and no false negatives; counting Bloom filters; HyperLogLog cardinality estimation; Count-Min Sketch frequency estimates; error/space trade-offs; use before expensive lookups.

**Practical outcome:** Estimate unique visitors and detect frequent IPs with bounded memory.

[Open Day 40 chapter](Day-40/Notes.md)

### Day 41 — Geospatial indexing: geohash and quadtree

**Topics:** Coordinates and distance; bounding boxes; geohash prefix cells; quadtree subdivision; R-tree overview; nearby search; cell-neighbor expansion; location updates; precision trade-offs.

**Practical outcome:** Find nearby drivers while avoiding boundary errors and overly large result sets.

[Open Day 41 chapter](Day-41/Notes.md)

### Day 42 — Unique ID generation: UUID and Snowflake

**Topics:** Random vs time-sortable IDs; UUID versions; Snowflake timestamp/worker/sequence; clock rollback; worker ID allocation; collision probability; database sequence; ordering and privacy trade-offs.

**Practical outcome:** Generate sortable IDs across multiple regions and handle clock rollback.

[Open Day 42 chapter](Day-42/Notes.md)

### Day 43 — Fan-out on write vs fan-out on read

**Topics:** Push vs pull timelines; celebrity users; hybrid feed; precomputation; write amplification; read amplification; ranking; freshness; backfill and fanout workers.

**Practical outcome:** Design a news feed for ordinary users and celebrities with a hybrid strategy.

[Open Day 43 chapter](Day-43/Notes.md)

### Day 44 — Pagination, compression and file chunking

**Topics:** Offset vs keyset/cursor pagination; stable ordering; snapshot consistency; compression codecs and CPU trade-off; chunked/multipart uploads; checksums; resumability; range requests; deduplication.

**Practical outcome:** Design pagination for a rapidly changing feed and resumable uploads on mobile networks.

[Open Day 44 chapter](Day-44/Notes.md)

### Day 45 — Classic design 1: URL shortener and Pastebin

**Topics:** Requirements; key generation; collision handling; redirect latency; cache; analytics; expiration; abuse prevention; large text storage; API and schema.

**Practical outcome:** Design short links and paste storage; calculate key space and read/write capacity.

[Open Day 45 chapter](Day-45/Notes.md)

### Day 46 — Classic design 2: Rate limiter

**Topics:** Token bucket, leaky bucket, fixed/sliding windows; distributed counters; local vs global limits; atomicity; clock; Redis Lua; fairness; fail-open/fail-closed.

**Practical outcome:** Design per-user and per-tenant limits across multiple API instances.

[Open Day 46 chapter](Day-46/Notes.md)

### Day 47 — Classic design 3: News feed / Twitter timeline

**Topics:** Follow graph; fanout; feed ranking; cache; pagination; celebrity hot keys; timeline materialization; freshness; deletion and moderation.

**Practical outcome:** Design home timeline for 100M users with celebrity traffic.

[Open Day 47 chapter](Day-47/Notes.md)

### Day 48 — Classic design 4: Chat application / WhatsApp

**Topics:** WebSocket gateways; connection registry; presence; message persistence; ordering; delivery/read receipts; offline sync; group fanout; push notifications; multi-device.

**Practical outcome:** Design one-to-one and group chat with reconnect and message deduplication.

[Open Day 48 chapter](Day-48/Notes.md)

### Day 49 — Classic design 5: Video streaming / YouTube / Netflix

**Topics:** Upload pipeline; transcoding; codecs; adaptive bitrate; HLS/DASH; object storage; CDN; manifests; DRM overview; metadata; recommendations; bandwidth planning.

**Practical outcome:** Design video upload, transcoding and global playback.

[Open Day 49 chapter](Day-49/Notes.md)

### Day 50 — Classic design 6: File storage / Dropbox / Drive

**Topics:** Metadata vs blob; chunking; multipart upload; content hashes; deduplication; sync protocol; versioning; conflict resolution; sharing permissions; object storage.

**Practical outcome:** Design sync across laptop and phone with offline edits.

[Open Day 50 chapter](Day-50/Notes.md)

### Day 51 — Classic design 7: Ride sharing / Uber / proximity service

**Topics:** Geospatial index; driver location ingestion; matching; dispatch; trip state machine; surge pricing overview; location freshness; idempotent booking; geo partitioning.

**Practical outcome:** Match nearby drivers and prevent two riders booking the same driver.

[Open Day 51 chapter](Day-51/Notes.md)

### Day 52 — Classic design 8: Notification system

**Topics:** Channel abstraction; preferences; templates; scheduling; fanout; provider adapters; retries; delivery receipts; dedupe; rate limits; quiet hours.

**Practical outcome:** Design email, SMS, push and in-app notification delivery.

[Open Day 52 chapter](Day-52/Notes.md)

### Day 53 — Classic design 9: Search autocomplete / typeahead

**Topics:** Prefix indexes; trie/FST; top-K ranking; popularity; personalization; typo tolerance; caching; update pipeline; latency budgets.

**Practical outcome:** Serve prefix suggestions at low latency while updating popularity.

[Open Day 53 chapter](Day-53/Notes.md)

### Day 54 — Classic design 10: Web crawler

**Topics:** URL frontier; politeness; robots rules; deduplication; canonicalization; fetch workers; DNS; content extraction; indexing; crawl scheduling; traps.

**Practical outcome:** Design a crawler that scales while respecting host limits.

[Open Day 54 chapter](Day-54/Notes.md)

### Day 55 — Classic design 11: Distributed cache and key-value store

**Topics:** Partitioning; replication; consistent hashing; eviction; TTL; hot keys; quorum; failure recovery; rebalancing; cache stampede; client routing.

**Practical outcome:** Design a Redis-like distributed cache with failure and rebalancing behavior.

[Open Day 55 chapter](Day-55/Notes.md)

### Day 56 — Classic design 12: Payment system

**Topics:** Payment state machine; idempotency; ledger double-entry; authorization/capture/refund; provider integration; reconciliation; outbox; audit; fraud boundaries; exactly-once effect.

**Practical outcome:** Design safe payment processing when provider responses time out.

[Open Day 56 chapter](Day-56/Notes.md)

### Day 57 — Classic design 13: E-commerce and ticket booking

**Topics:** Catalog; cart; inventory reservation; flash sale; oversell prevention; seat allocation; checkout saga; payment; order state; search and cache.

**Practical outcome:** Design a ticket booking system where thousands compete for the last seat.

[Open Day 57 chapter](Day-57/Notes.md)

### Day 58 — Classic design 14: Metrics and logging system

**Topics:** Agent ingestion; batching; partitioning; time-series storage; labels/cardinality; aggregation; retention; query path; alert evaluation; log indexing and audit separation.

**Practical outcome:** Ingest millions of samples/sec and support dashboards and alerting.

[Open Day 58 chapter](Day-58/Notes.md)

### Day 59 — System design interview framework and mock capstone

**Topics:** Clarify scope; prioritize requirements; estimate QPS/storage/bandwidth; API/data model; high-level diagram; deep dives; bottlenecks; consistency; failure modes; security; observability; trade-offs; communication and time management.

**Practical outcome:** Complete a 45-minute mock: design a global commerce platform, then answer senior-level follow-ups.

[Open Day 59 chapter](Day-59/Notes.md)


### Day 60 — Final mock interviews, revision and design defense

**Topics:** timed 45-minute and 60-minute interviews; requirement clarification under ambiguity; estimation drills; whiteboard communication; adapting to interviewer prompts; defending consistency and availability decisions; failure injection; trade-off comparison; self-review rubric; revision of weak areas.

**Practical outcome:** complete two timed mock interviews (one product design and one distributed systems design), record the session, score it against the rubric, and produce a one-page architecture decision record.

[Open Day 60 chapter](Day-60/Notes.md)

## Coverage checklist
- **Fundamentals:** scalability, statelessness, latency, throughput, availability, reliability, CAP, PACELC, consistency models and estimation — Days 01–04, 27.
- **Networking:** TCP/UDP, DNS, HTTP/HTTPS/TLS, REST, GraphQL, gRPC, WebSockets, long polling, SSE, CDN and proxies — Days 05–09.
- **Traffic:** L4/L7 load balancing, algorithms, service discovery, API gateway and rate limiting — Days 10–11.
- **Databases:** SQL/NoSQL, B-tree/LSM, normalization/denormalization, ACID/isolation, replication, sharding, hot keys, search, time-series and object storage — Days 12–17.
- **Caching:** patterns, eviction, invalidation, stampede/penetration, Redis, Memcached and CDN — Days 18–20.
- **Messaging:** queues/pub-sub/streams, Kafka/RabbitMQ/SQS, delivery semantics, idempotency, DLQ, backpressure, batch and stream processing — Days 21–23.
- **Distributed systems:** Paxos/Raft, election, locks, quorum, clocks, vector clocks, gossip, heartbeats, 2PC, Saga, outbox, CAP/PACELC and split brain — Days 24–27.
- **Architecture:** monolith/microservices, event-driven, CQRS, event sourcing, circuit breaker, retries, bulkheads, sidecar and service mesh — Days 28–31.
- **Reliability/operations:** redundancy, failover, multi-region, DR, observability, SLA/SLO/SLI, deployments, containers and Kubernetes — Days 32–36.
- **Security:** authentication/authorization, OAuth2, JWT, sessions, encryption, TLS, DDoS and validation — Days 37–38.
- **Specialized topics:** Bloom filter, HyperLogLog, Count-Min Sketch, geospatial indexing, UUID/Snowflake, fanout, pagination, compression and chunking — Days 39–42.
- **Classic design problems:** URL shortener, Pastebin, rate limiter, news feed, chat, video, file storage, ride sharing, notifications, autocomplete, crawler, distributed cache/KV, payment, e-commerce/ticket booking and metrics/logging — Days 43–56.
- **Interview framework:** full end-to-end interview, mock interviews and capstone — Days 57–60.

## Recommended core reading
- Martin Kleppmann, *Designing Data-Intensive Applications* — data models, storage, replication, partitioning, transactions, distributed systems and stream processing.
- Alex Xu, *System Design Interview*, Volumes 1 and 2 — interview-oriented design walkthroughs.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) — open-source topic index and practice material.
- [ByteByteGo](https://bytebytego.com/) and [Hello Interview](https://www.hellointerview.com/) — supplementary visual explanations and interview practice.
- [Google SRE Books](https://sre.google/books/) — reliability, SLOs and operations.
- [Amazon Builders' Library](https://aws.amazon.com/builders-library/) — production failure handling and engineering trade-offs.
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/) — architecture patterns.

## Foundational papers and technical references
- [CAP proof — Gilbert and Lynch](https://doi.org/10.1145/564585.564601)
- [PACELC — Daniel Abadi](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf)
- [Raft paper](https://raft.github.io/raft.pdf)
- [Paxos Made Simple — Leslie Lamport](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
- [Time, Clocks and the Ordering of Events — Lamport](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)
- [Dynamo paper](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html)
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/current/)
- [Redis documentation](https://redis.io/docs/latest/)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Kubernetes documentation](https://kubernetes.io/docs/home/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

**Copyright and research note:** use books and articles as references, not as material to copy. Explain concepts in original language, cite the primary source and verify version-sensitive product behavior against current official documentation.
