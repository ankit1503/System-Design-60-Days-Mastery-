# Complete System Design — 60-Day Mastery Course

> **Audience:** engineers preparing for mid-level to senior software/system-design interviews. **Method:** understand simply, draw it, estimate it, implement a small version, test failure cases, then defend trade-offs aloud.

## How to use each lesson
Read the use case, define requirements, draw the architecture, do the worked calculation or reasoning, answer follow-ups, and complete the exercise. The daily sections deliberately use one consistent interview method so you learn a repeatable way to think rather than memorize diagrams.

## Day 01 — Foundations and the system-design interview method
See the full beginner lesson in [Day 01 Notes](Day-01/Notes.md). It introduces functional/non-functional requirements, a URL shortener, APIs, data model, high-level architecture, a runnable Python+SQLite example, assignments and interview questions.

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

### Day 03 — Availability, reliability, durability and SLOs

**Why it matters.** Availability, reliability, durability and SLOs is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A payment service promises 99.95% monthly availability and must never lose acknowledged transactions.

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

### Day 04 — Capacity estimation and back-of-the-envelope math

**Why it matters.** Capacity estimation and back-of-the-envelope math is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Estimate traffic, storage and bandwidth for a social app with 10 million daily active users.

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

### Day 05 — Queueing theory, Little’s Law and tail latency

**Why it matters.** Queueing theory, Little’s Law and tail latency is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A worker pool receives bursts that sometimes exceed processing capacity.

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

### Day 06 — API design: REST, RPC, GraphQL and contracts

**Why it matters.** API design: REST, RPC, GraphQL and contracts is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Design task APIs for create, read, update, delete, filtering and pagination.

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

### Day 07 — Data modeling and relational database fundamentals

**Why it matters.** Data modeling and relational database fundamentals is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Model users, orders, products and order items with integrity constraints.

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

### Day 08 — SQL indexes and query optimization

**Why it matters.** SQL indexes and query optimization is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Optimize a query that filters orders by customer and sorts by newest first.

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

### Day 09 — Transactions, isolation and concurrency control

**Why it matters.** Transactions, isolation and concurrency control is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Two buyers attempt to purchase the last unit of stock simultaneously.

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

### Day 10 — Replication, read replicas and consistency

**Why it matters.** Replication, read replicas and consistency is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A user updates a profile but a read replica still returns the old value.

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

### Day 11 — Sharding and partitioning

**Why it matters.** Sharding and partitioning is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A growing events table no longer fits comfortably on one database node.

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

### Day 12 — NoSQL data models and choosing storage

**Why it matters.** NoSQL data models and choosing storage is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Choose storage for user sessions, flexible product attributes and relationship traversal.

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

### Day 13 — Caching fundamentals and cache-aside

**Why it matters.** Caching fundamentals and cache-aside is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Product detail reads overwhelm the primary database with repeated identical requests.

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

### Day 14 — Distributed caching and cache consistency

**Why it matters.** Distributed caching and cache consistency is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Several application instances cache the same user profile and must handle invalidation.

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

### Day 15 — Message queues and asynchronous processing

**Why it matters.** Message queues and asynchronous processing is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** After an order is placed, email and invoice work should run independently.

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

### Day 16 — Event-driven architecture and event sourcing

**Why it matters.** Event-driven architecture and event sourcing is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** An auditable ledger needs a history of every money movement.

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

### Day 17 — Stream processing and real-time analytics

**Why it matters.** Stream processing and real-time analytics is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Count events per campaign in rolling five-minute windows.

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

### Day 18 — Load balancing and traffic routing

**Why it matters.** Load balancing and traffic routing is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Distribute traffic across healthy API instances in multiple availability zones.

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

### Day 19 — CDNs, edge caching and media delivery

**Why it matters.** CDNs, edge caching and media delivery is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Deliver images and video to users across continents.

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

### Day 20 — Object storage and file upload systems

**Why it matters.** Object storage and file upload systems is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Users upload multi-gigabyte videos over unreliable mobile connections.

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

### Day 21 — Search systems and autocomplete

**Why it matters.** Search systems and autocomplete is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Search products by title, brand, category and typo-tolerant prefix.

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

### Day 22 — Rate limiting, quotas and admission control

**Why it matters.** Rate limiting, quotas and admission control is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Protect an API from one tenant consuming all shared capacity.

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

### Day 23 — Retries, timeouts, circuit breakers and bulkheads

**Why it matters.** Retries, timeouts, circuit breakers and bulkheads is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A downstream recommendation service becomes slow and ties up request threads.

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

### Day 24 — Idempotency, deduplication and exactly-once effects

**Why it matters.** Idempotency, deduplication and exactly-once effects is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A payment request times out after the bank has already processed it.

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

### Day 25 — Microservices boundaries and service decomposition

**Why it matters.** Microservices boundaries and service decomposition is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A monolith's checkout, catalog and payment modules need clearer ownership.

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

### Day 26 — API gateway, BFF and service mesh

**Why it matters.** API gateway, BFF and service mesh is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Mobile, web and partner clients need different API compositions and policies.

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

### Day 27 — Authentication, authorization and identity

**Why it matters.** Authentication, authorization and identity is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A SaaS app supports password login, SSO, organizations and role-based access.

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

### Day 28 — Security architecture and threat modeling

**Why it matters.** Security architecture and threat modeling is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A file-sharing service must prevent account takeover and cross-tenant data leaks.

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

### Day 29 — Observability: logs, metrics, traces and profiling

**Why it matters.** Observability: logs, metrics, traces and profiling is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A checkout request is slow across several services and dashboards are ambiguous.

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

### Day 30 — Deployment strategies and release safety

**Why it matters.** Deployment strategies and release safety is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Deploy a new schema and API version without interrupting thousands of users.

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

### Day 31 — Disaster recovery, backup and multi-region design

**Why it matters.** Disaster recovery, backup and multi-region design is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A regional outage takes down the primary API and database.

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

### Day 32 — Multi-region systems and global consistency

**Why it matters.** Multi-region systems and global consistency is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Global users need low latency while payment data must remain correct.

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

### Day 33 — Distributed consensus and coordination

**Why it matters.** Distributed consensus and coordination is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A replicated metadata service must elect one leader and commit writes safely.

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

### Day 34 — CAP, PACELC and consistency trade-offs

**Why it matters.** CAP, PACELC and consistency trade-offs is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A key-value service must decide what to do during a network partition.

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

### Day 35 — Distributed locks, leases and fencing tokens

**Why it matters.** Distributed locks, leases and fencing tokens is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Two workers must coordinate a scheduled settlement job without stale owners writing.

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

### Day 36 — Unique IDs, time and ordering

**Why it matters.** Unique IDs, time and ordering is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A global service needs unique sortable IDs across many regions.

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

### Day 37 — Database migrations and online schema change

**Why it matters.** Database migrations and online schema change is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Rename a database column while old and new application versions run together.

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

### Day 38 — Multi-tenant SaaS architecture

**Why it matters.** Multi-tenant SaaS architecture is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** A SaaS platform serves many small tenants and a few large enterprise tenants.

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

### Day 39 — Notifications platform

**Why it matters.** Notifications platform is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Send email, SMS, push and in-app messages with preferences and delivery tracking.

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

### Day 40 — Chat and real-time messaging

**Why it matters.** Chat and real-time messaging is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Support one-to-one and group messaging across multiple devices.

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

### Day 41 — News feed and timeline generation

**Why it matters.** News feed and timeline generation is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Build a personalized feed for users following thousands of accounts.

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

### Day 42 — Social graph: follow, friend and recommendation edges

**Why it matters.** Social graph: follow, friend and recommendation edges is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Support follow/unfollow, mutual friends and friend recommendations.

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

### Day 43 — Ride-hailing and geospatial matching

**Why it matters.** Ride-hailing and geospatial matching is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Match nearby drivers to riders using changing GPS locations.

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

### Day 44 — E-commerce catalog, cart, checkout and inventory

**Why it matters.** E-commerce catalog, cart, checkout and inventory is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Sell limited inventory during a flash sale without overselling or double charging.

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

### Day 45 — Payment system and ledger

**Why it matters.** Payment system and ledger is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Transfer money between accounts with auditable, balanced entries.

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

### Day 46 — Video streaming platform

**Why it matters.** Video streaming platform is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Upload a 4K video and stream it on devices with different network speeds.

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

### Day 47 — Photo sharing and image processing

**Why it matters.** Photo sharing and image processing is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Generate optimized thumbnails and variants after a photo upload.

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

### Day 48 — Cloud file storage and synchronization

**Why it matters.** Cloud file storage and synchronization is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Synchronize files across laptop and phone, including offline edits.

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

### Day 49 — Collaborative editing and CRDT/OT

**Why it matters.** Collaborative editing and CRDT/OT is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Allow two people to edit the same document concurrently.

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

### Day 50 — Metrics, logs and time-series ingestion

**Why it matters.** Metrics, logs and time-series ingestion is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Ingest millions of time-series samples per second and query them efficiently.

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

### Day 51 — Logging pipeline and audit trails

**Why it matters.** Logging pipeline and audit trails is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Collect searchable operational logs and tamper-resistant audit events.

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

### Day 52 — Feature flags and experimentation platform

**Why it matters.** Feature flags and experimentation platform is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Roll out a new checkout flow to 5% of users and measure outcomes.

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

### Day 53 — Recommendation systems architecture

**Why it matters.** Recommendation systems architecture is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Recommend personalized products with offline training and online ranking.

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

### Day 54 — ML inference serving and GPU capacity

**Why it matters.** ML inference serving and GPU capacity is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Serve image segmentation inference with predictable GPU latency and throughput.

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

### Day 55 — RAG and vector search architecture

**Why it matters.** RAG and vector search architecture is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Answer enterprise questions from internal documents with citations.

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

### Day 56 — System design for AI agents and tool execution

**Why it matters.** System design for AI agents and tool execution is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** An assistant uses tools to complete a workflow safely despite timeouts and retries.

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

### Day 57 — Cost optimization and FinOps

**Why it matters.** Cost optimization and FinOps is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Cloud spend rises sharply while traffic and successful transactions change.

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

### Day 58 — Architecture reviews, ADRs and technical trade-offs

**Why it matters.** Architecture reviews, ADRs and technical trade-offs is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Choose between database and architecture options and record the reasoning.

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

### Day 59 — Low-level design: object modeling and SOLID

**Why it matters.** Low-level design: object modeling and SOLID is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Design a parking lot with vehicles, floors, spots, tickets and payments.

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

### Day 60 — Low-level design: concurrency and thread safety

**Why it matters.** Low-level design: concurrency and thread safety is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Make a seat allocator safe when multiple threads reserve the same seat.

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

### Day 61 — Low-level design: patterns and testing

**Why it matters.** Low-level design: patterns and testing is a recurring design decision in production systems. A strong engineer can explain the concept in plain language, identify when it is useful, and describe the failure or cost it introduces.

**Real-world problem.** Support card, UPI and wallet payment providers behind a maintainable interface.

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

## Final capstone and interview readiness
Use the six practical projects in [PRACTICAL-PROJECTS.md](PRACTICAL-PROJECTS.md), then select one capstone and prepare a 45-minute interview presentation. Include requirements, estimation, APIs, schema, architecture, consistency, failure paths, security, SLOs, deployment, disaster recovery, cost and evolution. Use the [follow-up question bank](FOLLOW-UP-QUESTION-BANK.md) to stress-test every design.
