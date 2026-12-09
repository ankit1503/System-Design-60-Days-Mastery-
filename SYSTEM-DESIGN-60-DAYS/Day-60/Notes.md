# Day 60 — Final Mock Interviews, Revision and Design Defense

**Learning outcome:** Apply the topic under interview conditions, show assumptions and units, and defend trade-offs with evidence.

## Goal

Prove you can apply the concepts without following a prepared chapter. Complete two timed mock interviews and one architecture review.

## Mock 1: Product system (45 minutes)

Design a news feed or chat application:
- 0–5 min: clarify requirements and assumptions.
- 5–10 min: estimate QPS, storage, bandwidth and concurrency.
- 10–15 min: APIs, data model and invariants.
- 15–25 min: high-level architecture.
- 25–35 min: bottleneck, consistency and failure deep dive.
- 35–42 min: security, observability, deployment and DR.
- 42–45 min: summarize trade-offs and evolution.

## Mock 2: Distributed systems (45 minutes)

Design a distributed key-value store or payment processing system. Interviewer follow-ups should include:
- network partition and split brain;
- leader failure and quorum;
- duplicate request and timeout after commit;
- hot key and rebalancing;
- replication lag and stale read;
- region outage and data recovery;
- p99 latency and overload.

## Mock 3: Architecture review

Review an intentionally flawed design:
- one database primary with no backups;
- app-local sessions behind round-robin load balancer;
- unlimited retries;
- unbounded queue;
- payment side effect before durable idempotency record;
- no authorization on object IDs;
- cache of private data shared across users;
- no metrics/traces.

Identify each failure, rank by severity, propose a minimal safe fix and explain residual risk.

## Final revision checklist

- [ ] I can explain scale-up vs scale-out and statelessness.
- [ ] I can calculate QPS, storage, bandwidth and concurrency.
- [ ] I can compare TCP/UDP, HTTP versions, REST/GraphQL/gRPC and realtime protocols.
- [ ] I can choose load-balancing and rate-limiting strategies.
- [ ] I can model SQL/NoSQL data, indexes, transactions, replication and sharding.
- [ ] I can choose cache patterns and handle invalidation/stampede.
- [ ] I can explain messaging guarantees, idempotency, DLQ and backpressure.
- [ ] I can reason about consensus, clocks, quorum, CAP/PACELC and distributed transactions.
- [ ] I can defend monolith/microservices and resilience patterns.
- [ ] I can define SLI/SLO/SLA, observability, deployment and DR.
- [ ] I can threat-model authentication, authorization, encryption and abuse.
- [ ] I can design the classic systems in Days 45–58.

## How to improve after a mock

Write down:
1. Questions you failed to clarify.
2. Estimates with incorrect units.
3. Missing invariants or source-of-truth decisions.
4. Failure cases you forgot.
5. Trade-offs you could not defend.
6. Topics that took too long.

Re-read only the weak chapters, then repeat the same prompt from a blank page. Improvement is demonstrated by clearer reasoning, not memorized diagrams.

## Final spoken answer template

“The core requirements are ____. The expected workload is ____. The critical invariant is ____. I choose ____ because ____. The main bottleneck is likely ____, which I would validate with ____. During failure ____, the system ____. The trade-off is ____. I would evolve the design when metric ____ crosses ____.”

## Further reading
- [Google SRE Books](https://sre.google/books/)
- [Amazon Builders' Library](https://aws.amazon.com/builders-library/)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Hello Interview](https://www.hellointerview.com/)
- Alex Xu, *System Design Interview*, Vol. 1 and 2.
