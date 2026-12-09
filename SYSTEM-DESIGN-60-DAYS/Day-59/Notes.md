# Day 59 — System Design Interview Framework: A Repeatable 45-Minute Method

**Learning outcome:** Apply the topic under interview conditions, show assumptions and units, and defend trade-offs with evidence.

## 1. Clarify requirements (5 minutes)

Ask who uses the system, top user journeys, what is in/out of scope, expected scale, latency/availability targets, consistency requirements, retention, privacy and geographic scope. Separate functional requirements (“what it does”) from non-functional requirements (“how well it does it”).

Prioritize 3–5 core requirements. Do not design every feature mentioned in the prompt.

## 2. Estimate scale (5 minutes)

Estimate DAU, requests/user, average and peak QPS, read/write ratio, payload size, storage growth, bandwidth and concurrency. State assumptions and units. Use ranges where uncertain.

## 3. Define APIs and data model (5 minutes)

Sketch 3–6 key endpoints/events. Define primary entities, keys, indexes, relationships, invariants and source of truth. Identify which operations need transactions and which can be asynchronous.

## 4. Draw high-level design (10 minutes)

Start with client, gateway/load balancer, stateless service, database and external dependencies. Add cache, queue, object storage, search or CDN only when requirements justify them. Label sync/async edges and data ownership.

## 5. Deep dive into bottlenecks (10 minutes)

Pick the hardest one or two: hot keys, fanout, write throughput, p99 latency, ordering, consistency, global scale or media delivery. Estimate capacity and show how the design evolves.

## 6. Failures, security and operations (5 minutes)

Walk through node failure, network partition, duplicate requests, slow dependency, overload, region loss and data corruption. Discuss timeouts, retries, idempotency, backpressure, authentication, authorization, encryption, logs, metrics, traces, SLOs and DR.

## 7. Trade-offs and wrap-up (5 minutes)

State why you chose the design, what you deliberately deferred, the main trade-off and what metric would trigger redesign. End with a clear summary.

## Diagram checklist

- Client and trust boundaries.
- Gateway/load balancer and routing.
- Service ownership and data stores.
- Sync request and async event paths.
- Cache/source of truth.
- Replication/partitioning.
- Failure domains and failover.
- Metrics/logs/traces and security controls.

## Common interview mistakes

- Starting with technology names before requirements.
- Ignoring scale estimates and units.
- Drawing boxes without explaining data flow.
- Treating a queue as unlimited capacity.
- Claiming exactly-once delivery without idempotency.
- Ignoring stale reads and duplicate requests.
- Adding microservices prematurely.
- Forgetting operational complexity, security and cost.

## Evaluation rubric (0–4 each)

1. Requirement clarity and scope.
2. Quantitative reasoning.
3. API/data modeling.
4. Architecture correctness.
5. Scalability and bottleneck reasoning.
6. Consistency and failure handling.
7. Security and operations.
8. Communication and trade-off quality.

A strong answer scores at least 3 in every category. A perfect diagram cannot compensate for unclear requirements or incorrect invariants.

## Practice prompt and answer outline

**Prompt:** Design a global ticket booking platform.

**Answer outline:** clarify event/seat inventory and hold semantics; estimate flash-sale traffic; define browse/hold/confirm/cancel APIs; model seats with unique constraints and reservation expiry; use cache/search for discovery but authoritative DB for seat allocation; admission control and queue for burst; payment saga with idempotency; notifications async; observability and DR; discuss active region/write authority and failover.

## Further reading
- [Hello Interview](https://www.hellointerview.com/)
- [ByteByteGo](https://bytebytego.com/)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- Alex Xu, *System Design Interview*, Vol. 1 and 2.
