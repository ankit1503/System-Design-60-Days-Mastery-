# System Design — 60-Day Interview Mastery

A code-first programme for high-bar software engineering interviews at Google, Meta, Amazon, Microsoft, Netflix, Uber, Stripe, Adobe and similar product/infrastructure companies. The goal is to independently scope a problem, estimate scale, design APIs/data models, reason about distributed failures, explain trade-offs and implement critical components. This is preparation, not a guarantee; expectations vary by role and level.

## Study method
Daily 2–3 hours: 45 min concepts, 60 min diagrams/coding, 30 min interview practice, 15 min revision. For every concept ask: what problem does it solve, how does it work, when is it appropriate, what fails, and what does it cost? Draw diagrams yourself; label arrows and distinguish sync/async. Type code, test it, inject failures and rebuild without notes.

## 60-day curriculum

### Phase 1 — Foundations and interview method
| Day | Topic | Outcome |
|---|---|---|
| 01 | System design; functional vs non-functional requirements | Scope a vague product |
| 02 | Latency, throughput, concurrency, availability, durability | Calculate core metrics |
| 03 | Capacity estimation: QPS, storage, bandwidth | Estimate workload |
| 04 | DNS, TCP, TLS, HTTP/1.1, HTTP/2, HTTP/3 | Trace a request |
| 05 | REST, RPC, pagination, idempotency, API contracts | Design robust APIs |
| 06 | Monolith, modular monolith, microservices | Choose boundaries |
| 07 | Load balancers, reverse proxies, API gateways | Explain routing |
| 08 | Interview framework and diagrams | Structure a 45-minute answer |

### Phase 2 — Databases and distributed systems
| Day | Topic | Outcome |
|---|---|---|
| 09 | Relational databases, schemas, indexes, query plans | Model and optimize data |
| 10 | NoSQL: key-value, document, wide-column, graph | Match store to access pattern |
| 11 | ACID, isolation, MVCC, transaction anomalies | Reason about correctness |
| 12 | Replication: leader/follower, sync/async, quorum | Understand lag/failover |
| 13 | Partitioning, sharding, consistent hashing, hotspots | Choose shard keys |
| 14 | CAP, PACELC, consistency models | Explain trade-offs |
| 15 | Distributed locks, leases, fencing tokens | Prevent stale ownership |
| 16 | Consensus: Raft/Paxos concepts | Understand leader election |
| 17 | 2PC, Saga, transactional outbox | Coordinate workflows |
| 18 | Queues, pub/sub, event logs | Design async processing |
| 19 | Delivery semantics, ordering, deduplication, replay | Build reliable consumers |
| 20 | Search, inverted indexes, autocomplete | Design indexing/query paths |

### Phase 3 — Performance, reliability, security and operations
| Day | Topic | Outcome |
|---|---|---|
| 21 | Caching patterns and invalidation | Design TTL and stampede protection |
| 22 | CDN, edge caching, object storage | Serve media efficiently |
| 23 | Rate limiting: token/leaky bucket, sliding windows | Implement a limiter |
| 24 | Timeouts, retries, backoff, circuit breakers | Prevent cascading failures |
| 25 | Bulkheads, backpressure, load shedding | Protect critical paths |
| 26 | SLI, SLO, SLA, error budgets | Define reliability targets |
| 27 | Logs, metrics, traces | Debug distributed requests |
| 28 | Authentication, authorization, OAuth, JWT, secrets | Threat-model APIs |
| 29 | Multi-region, disaster recovery, RPO/RTO | Plan failover |
| 30 | Rolling, blue/green, canary deployment | Release safely |
| 31 | Autoscaling, cloud capacity and cost | Balance cost/performance |
| 32 | Failure-mode analysis and production readiness | Review like an operator |

### Phase 4 — Low-level design and implementation
| Day | Topic | Outcome |
|---|---|---|
| 33 | SOLID, cohesion, coupling, composition | Design maintainable modules |
| 34 | Domain modelling, entities, value objects | Translate requirements into objects |
| 35 | Strategy, factory, observer, adapter, decorator | Apply patterns appropriately |
| 36 | Threads, locks, atomics, race conditions | Find shared-state bugs |
| 37 | LLD: parking lot and elevator | Design classes/interfaces/tests |
| 38 | Service implementation, validation, error contracts | Build a small service |
| 39 | Unit, integration, contract, load, chaos testing | Build test strategy |
| 40 | Code review, refactoring, extensibility | Defend implementation |

### Phase 5 — Canonical system design problems
| Day | System | Core skills |
|---|---|---|
| 41 | URL shortener | ID generation, redirects, cache, analytics |
| 42 | Pastebin/document storage | Object storage, metadata, expiry, ACL |
| 43 | News feed | Fanout-on-write/read, ranking, celebrity problem |
| 44 | Chat/messaging | WebSockets, presence, ordering, receipts |
| 45 | Notification platform | Preferences, templates, retries, providers |
| 46 | Photo/video sharing | Upload, transcoding, metadata, CDN |
| 47 | Ride-hailing dispatch | Geospatial index, matching, realtime state |
| 48 | E-commerce checkout/inventory | Reservation, idempotency, Saga |
| 49 | Payment ledger | Double-entry, immutable records, reconciliation |
| 50 | Search autocomplete | Prefix retrieval, ranking, freshness |
| 51 | Metrics/log ingestion | High write throughput, aggregation, retention |
| 52 | Cloud file sync/collaborative editing | Change logs, conflict resolution |

### Phase 6 — Advanced architecture and mocks
| Day | Topic | Outcome |
|---|---|---|
| 53 | Multi-tenant SaaS and noisy-neighbour isolation | Tenant-aware architecture |
| 54 | Workflow orchestration and long-running jobs | Durable state machines |
| 55 | Real-time analytics and stream processing | Windows and late events |
| 56 | ML inference platform and feature serving | Model serving and rollout |
| 57 | RAG/LLM application architecture | Ingestion, retrieval, evaluation |
| 58 | Advanced trade-offs and engineering case studies | Compare alternatives |
| 59 | Two timed mock interviews | Improve communication |
| 60 | End-to-end capstone and presentation | Defend complete design |

## Interview framework
1. Clarify users, scope, user journeys and out-of-scope features.
2. Prioritize functional and non-functional requirements.
3. State assumptions; estimate average/peak QPS, storage, bandwidth and concurrency.
4. Define APIs, entities, access patterns and source-of-truth data.
5. Draw the simplest viable architecture and explain every component/arrow.
6. Walk through one read path and one write path.
7. Deep-dive the two most important bottlenecks/correctness challenges.
8. Explain consistency, availability, failures, retries and recovery.
9. Cover security, observability, deployment and cost.
10. Summarize trade-offs and what changes at 10x scale.

## Standard daily lesson
Every expanded lesson should include plain-language intuition, prerequisites, internal mechanics, diagrams, worked calculations, runnable code and tests, failure scenarios, security/cost implications, alternatives, 15+ interview questions with answers, assignments with solutions, revision notes and a spoken-explanation prompt.

## Capstone
Build a multi-tenant media-sharing platform: user/media APIs; signed uploads and object storage; async thumbnail/transcode workers; metadata DB and search index; CDN; notification pipeline; auth, quotas and rate limits; idempotent operations; dashboards, SLOs, load tests and failure drills. Deliver requirements, estimates, API contract, schema, architecture/sequence diagrams, two implemented critical components, tests, threat model, runbook, cost assumptions and a 15-minute presentation.

## Primary references
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Google SRE resources](https://sre.google/resources/) and [SRE Workbook](https://sre.google/workbook/index/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Builders' Library](https://aws.amazon.com/builders-library/)
- [Martin Kleppmann](https://martin.kleppmann.com/)
- [Kafka documentation](https://kafka.apache.org/documentation/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- Engineering blogs: [Meta](https://engineering.fb.com/), [Netflix](https://netflixtechblog.com/), [Uber](https://www.uber.com/blog/engineering/), [Stripe](https://stripe.com/blog/engineering), [Discord](https://discord.com/blog).

Use primary documentation to verify details. Do not copy proprietary course text or memorize diagrams without understanding the workload and constraints.

## Progress
- [ ] Days 01–08 Foundations
- [ ] Days 09–20 Data/distributed systems
- [ ] Days 21–32 Reliability/security/performance
- [ ] Days 33–40 Low-level design
- [ ] Days 41–52 Case studies
- [ ] Days 53–60 Advanced systems/mocks

Start: [Day 01](Day-01/Notes.md)
