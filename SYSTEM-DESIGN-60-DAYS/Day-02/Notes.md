# Day 02 — Performance fundamentals: latency, throughput and concurrency

**Chapter format:** This is a standalone study chapter. Read it without needing the roadmap or another day. The chapter includes the learning objective, practical context, architecture, interview perspective and exercises. Treat the further-reading links as a starting bibliography, not as a substitute for understanding the guarantees and limitations in the underlying sources.

### Day 02 — Performance fundamentals: latency, throughput and concurrency

**Why it matters.** Performance fundamentals: latency, throughput and concurrency is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** An API serves 1 million daily users; measure p50/p95/p99 and find the first bottleneck.

**Simple explanation.** Start by identifying the work the system performs, the data it owns, and the promise it makes to users. Then identify the constraint that matters most. Avoid technology-first answers: a database, cache, queue or microservice is useful only when it solves a requirement. Define the happy path and at least one failure path before optimizing.

**Core concepts to master.** Define the terms precisely; explain what they protect or improve; know their limits; and compare at least one alternative. Be able to discuss correctness, latency, throughput, capacity, failure isolation, data freshness, operational complexity and cost where relevant. Separate a mechanism (for example, a queue) from the guarantee it does or does not provide (for example, durable acceptance or exactly-once business effects).

**Architecture sketch.** Draw client → entry/API → core logic → authoritative store. Add cache for repeated reads, queue/worker for independent slow work, and external providers only when the scenario requires them. Label each arrow with request, response, event, replication or bytes. Mark synchronous and asynchronous edges, trust boundaries, source of truth, timeout/retry behavior and observability. This is a starting shape, not a mandatory architecture.

```mermaid
flowchart LR
 C[Client] --> G[Gateway / API]
 G --> S[Core service]
 S --> D[(Source of truth)]
 S -. async event .-> Q[(Queue)]
 Q --> W[Worker]
 S --> M[Metrics / logs / traces]
```

**Worked example and design method.** For the problem above: (1) clarify actors and the most important user journeys; (2) state functional requirements and measurable non-functional targets; (3) estimate average and peak workload with units; (4) define API contracts and data invariants; (5) draw the simplest design; (6) trace one successful request; (7) trace timeout, duplicate, overload and dependency outage; (8) identify the bottleneck and add only the mechanism that addresses it. Explain the chosen trade-off and when you would revisit it.

**Production uses.** This topic appears in consumer apps, fintech, commerce, media, SaaS and internal platforms. In production, connect the design to measurable outcomes: user-visible latency, successful operations, data correctness, error budget, cost per successful action and time to recover. A component being healthy does not prove the end-to-end journey is healthy.

**Interview perspective — common follow-ups.**
1. Explain the idea to a new engineer without jargon.
2. What requirement makes this design necessary? Could a simpler design work?
3. What is the source of truth? What data may be stale, cached or recomputed?
4. What happens if the request is retried, delivered twice or times out after the side effect succeeds?
5. What is the likely bottleneck at 10× traffic? Which metric would prove it?
6. What failure has the largest blast radius, and how do you contain it?
7. What is the main alternative, and what would make you choose it instead?
8. What would you deliberately defer in version one?

**Practical exercise.** Build a small version or simulation of the central mechanism using a language you know. Keep the first version local and understandable. Add input validation, tests, basic metrics and one injected failure. Record test setup, workload, results and limitations. Do not claim performance from an unrepeatable single run.

**Assignment with answer guide.** Design the scenario in the problem statement. Your answer should include: requirements and assumptions; API or event contract; data model and invariants; architecture diagram; one worked capacity estimate; failure handling; observability; security/privacy concerns; and at least two alternatives. **Answer guide:** choose the simplest design that satisfies the stated constraints, state why it works, name its cost, and show a test that could falsify your assumptions. Exact technology choices are less important than the reasoning.

**Chart to draw.** Create a chart relevant to the topic: offered load vs completed throughput; load vs p95/p99 latency; storage growth over time; cache hit ratio vs database QPS; replication lag; queue depth; cost per successful operation; or error-budget burn. Label axes, units, assumptions and the saturation/target point. A chart without units or workload assumptions is not evidence.

**Follow-up challenge.** Re-design the same system for 10× traffic, then for a regional failure, then for a strict correctness requirement. Explain which components change and which do not. Finish with a 60-second summary: “The requirement is ____. I choose ____ because ____. The trade-off is ____. The main failure mode is ____. I would monitor ____ and evolve the design when ____.”

**Self-check.** [ ] I can explain the concept simply. [ ] I can draw the request/data flow. [ ] I can state the source of truth and invariants. [ ] I can estimate capacity with units. [ ] I can explain retries and partial failure. [ ] I can defend a trade-off and name a metric.

## Further reading and primary references
- [Google Site Reliability Engineering](https://sre.google/books/) — reliability, monitoring, overload and operations.
- [Amazon Builders' Library](https://aws.amazon.com/builders-library/) — production engineering patterns and operational trade-offs.
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/) — cloud patterns and reference architectures.
- [Martin Fowler — Patterns of Distributed Systems](https://martinfowler.com/articles/patterns-of-distributed-systems/) — distributed systems concepts and implementation patterns.
- [System Design Primer](https://github.com/donnemartin/system-design-primer) — open-source topic map and interview practice.
- [Designing Data-Intensive Applications — publisher page](https://dataintensive.net/) — deeper background on data systems; use the book through legitimate access.

**Reading rule:** use vendor documentation to verify exact product behavior, and use books/papers to understand underlying principles. Do not treat a blog diagram as a universal design prescription.
