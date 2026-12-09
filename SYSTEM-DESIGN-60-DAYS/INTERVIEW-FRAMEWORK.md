# System Design Interview Framework

A system design interview evaluates reasoning under constraints, not the ability to recite an architecture.

## 1. Clarify the problem (3–5 minutes)
Ask who the users are, the main journeys, read/write mix, freshness/latency expectations, consistency needs, traffic/growth/geography/retention and out-of-scope features. If numbers are missing, state assumptions explicitly.

## 2. Prioritize requirements
Functional = behaviour (create post, upload photo, charge card). Non-functional = quality (latency, throughput, availability, durability, consistency, privacy, security, cost, operability). Prioritize 3–5 critical requirements.

## 3. Estimate scale
- Average QPS = requests/day ÷ 86,400.
- Peak QPS = average QPS × stated peak factor.
- Storage = records/day × bytes/record × retention days.
- Bandwidth = requests/second × average payload bytes.
- In-flight concurrency ≈ arrival rate × average time in system (Little's Law: L = λW).
- Replicated storage ≈ raw storage × replica count, before overhead.
Example: 10M daily active users × 20 feed reads/day = 200M reads/day = about 2,315 average reads/s. At an assumed 5× peak, about 11,575 reads/s. State assumptions and units.

## 4. Define APIs
Specify method/path, request/response, authentication, errors and idempotency. Example:
```http
POST /v1/posts
Authorization: Bearer <token>
Idempotency-Key: <client-generated-key>
Content-Type: application/json

{"text":"hello","visibility":"friends"}
```
Consider cursor pagination, payload limits, timeouts, versioning and backwards compatibility. A timeout does not prove the server did not execute.

## 5. Model data around access patterns
For each entity identify primary key, tenant/owner boundary, fields read together, indexes, cardinality, write frequency, retention and deletion. Start with queries and consistency needs, then choose storage.
```sql
CREATE TABLE posts (
  post_id BIGINT PRIMARY KEY,
  author_id BIGINT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  body TEXT NOT NULL
);
CREATE INDEX posts_author_time
  ON posts(author_id, created_at DESC);
```
The index supports author filtering and time ordering but consumes storage and increases write work. Validate with query plans.

## 6. Draw the high-level design
```mermaid
flowchart LR
  C[Client] --> E[Edge / CDN]
  E --> G[API Gateway]
  G --> S[Application Service]
  S --> DB[(Primary Database)]
  S --> K[(Cache)]
  S --> Q[Message Broker]
  Q --> W[Background Workers]
  W --> O[(Object or Search Storage)]
```
Label sync/async paths. Explain each arrow. Do not add a technology because it is fashionable.

## 7. Deep-dive the two highest-risk areas
Examples: shard key/hot partitions, cache invalidation, fanout, queue ordering, duplicate processing, cross-region replication, indexes and rate limits. For each: workload → mechanism → alternatives → failures → metrics → cost.

## 8. Reliability, security and operations
Discuss bounded timeouts; retries with exponential backoff/jitter; idempotent writes; circuit breakers; bulkheads; backpressure; graceful degradation; backups and restore tests; RPO/RTO; least privilege; encryption; secrets; audit; logs/metrics/traces; SLOs; canary release and rollback.

## 9. Communicate trade-offs
Say: "I choose X because workload Y dominates; the cost is Z." Explain stale-read implications, why a relational DB may be enough initially, and what requirement change would force a redesign.

## 10. Time management (adapt to interview)
| Time | Activity |
|---|---|
| 0–5 min | Scope and requirements |
| 5–10 min | Estimates |
| 10–15 min | APIs and data model |
| 15–23 min | Architecture and flows |
| 23–42 min | Deep dives |
| 42–50 min | Reliability, security and summary |

## Self-evaluation (score 1–4)
Problem framing; quantitative reasoning; coherent architecture; data modelling/consistency; distributed failure handling; reliability/security/operations; trade-off reasoning; communication. Strong answers explain why a component exists, what workload it handles and what happens when it fails.
