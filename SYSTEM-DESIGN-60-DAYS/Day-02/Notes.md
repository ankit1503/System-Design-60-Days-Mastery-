# Day 02 — Scalability: Vertical Scaling, Horizontal Scaling and Stateless Services

**Learning outcome:** Explain what scalability means, distinguish vertical and horizontal scaling, identify bottlenecks, design stateless application instances, and understand where state belongs.

## 1. What does scalability mean?

A system is scalable when it can handle a larger workload by adding resources or changing its design while continuing to meet its performance, reliability and cost goals.

Imagine a small online store. At first, one server handles login, product browsing, cart and checkout. This is simple and may be the right design for the first version. When traffic grows, the same server may run out of CPU, memory, database connections or network capacity. The goal is not to add servers blindly. First identify which resource is limiting the workload.

Scalability is not the same as speed. A system can be fast at 100 users but fail at 100,000. A scalable design preserves acceptable latency and correctness as demand grows.

### Three dimensions of scalability

- **Load scalability:** more requests, users, events, data or background jobs.
- **Size scalability:** larger datasets, tenants, files or indexes.
- **Geographic scalability:** users and services distributed across regions with latency and data-locality constraints.

Always state what is growing. “We need to scale” is incomplete until you know whether reads, writes, storage, connections, CPU work, memory or geographic reach is increasing.

## 2. Vertical scaling (scale up)

Vertical scaling means giving one machine more resources: more CPU cores, RAM, faster storage or network bandwidth.

Example: a database server moves from 8 CPU cores and 32 GB RAM to 32 cores and 256 GB RAM.

**Advantages**
- Simple architecture: fewer machines and fewer network hops.
- Easier transactions and local coordination.
- Fewer distributed failure modes.
- Often a good first step for a small system.

**Disadvantages**
- Hardware has an upper limit.
- Large machines can be expensive and have long provisioning times.
- One machine can remain a single point of failure.
- A larger machine does not automatically solve a poor query, lock contention or bad data model.

Vertical scaling is often sensible before introducing distributed complexity. A single well-tuned relational database can support substantial workloads.

## 3. Horizontal scaling (scale out)

Horizontal scaling means adding more machines or instances and distributing work among them.

Example: instead of one application server handling 2,000 requests/s, run four application instances behind a load balancer, each handling approximately 500 requests/s under the same workload.

`Approximate capacity = instance count × sustainable capacity per instance`

This is only an estimate. Shared dependencies—database, cache, queue, network or a third-party API—may become the next bottleneck. Four web servers do not provide four times the end-to-end capacity if all requests overload one database.

**Advantages**
- Capacity can grow incrementally.
- Can improve availability when instances are spread across failure domains.
- Allows rolling deployments and elastic capacity.
- Commodity instances may be cheaper than one very large server.

**Disadvantages**
- Requires routing and service discovery.
- Network calls and partial failures become normal.
- State coordination, consistency and data partitioning become harder.
- Debugging and operations require better telemetry.

## 4. Stateless services: the foundation of easy horizontal scaling

A service instance is stateless when it does not need to retain client-specific session state locally between requests in order to process the next request.

Suppose a user logs in on server A. If the session exists only in server A's process memory, the next request may be routed to server B, which does not know that the user is logged in. This creates a sticky-session dependency.

A common scalable design stores session state in a shared system:
- signed, short-lived access token for suitable identity claims;
- shared session store such as Redis or a database;
- durable database for business data;
- object storage for uploaded files.

Now any healthy application instance can handle the next request.

**Important:** stateless does not mean “the whole system has no state.” It means application instances do not own irreplaceable per-user state in local memory. The system still has state in databases, caches, queues and object stores.

### Architecture comparison

```mermaid
flowchart TB
 subgraph Before["Sticky local session"]
  U[User] --> LB1[Load balancer]
  LB1 --> A1[App A: session in RAM]
  LB1 --> B1[App B: no session]
 end
 subgraph After["Shared session / token"]
  U2[User] --> LB2[Load balancer]
  LB2 --> A2[App A]
  LB2 --> B2[App B]
  A2 --> S[(Shared session store)]
  B2 --> S
 end
```

With shared session storage, either instance can validate the session. With signed tokens, an instance can validate the token signature and claims without fetching a session on every request, but revocation and token lifetime need careful design.

## 5. Scale the complete request path

A typical web application contains multiple capacity boundaries:

```mermaid
flowchart LR
 C[Clients] --> LB[Load balancer]
 LB --> A1[App instance 1]
 LB --> A2[App instance 2]
 LB --> A3[App instance 3]
 A1 --> R[(Cache)]
 A2 --> R
 A3 --> R
 R --> D[(Database)]
 A1 --> Q[(Queue)]
 A2 --> Q
 A3 --> Q
 Q --> W[Workers]
 A1 --> O[(Object storage)]
```

Adding application instances can increase request handling capacity, but it can also multiply pressure on the database. If each instance opens 100 database connections, 20 instances could attempt 2,000 connections. The database may become less stable, not more scalable.

Scale each layer according to its workload:
- application tier: CPU, memory, request concurrency;
- database: query efficiency, IOPS, connections, write throughput;
- cache: hit ratio, memory, network and hot keys;
- queue: backlog, oldest message age and consumer throughput;
- workers: CPU/GPU, concurrency, downstream limits;
- object storage/CDN: bytes, request rate and egress.

## 6. Scaling is limited by bottlenecks

Amdahl's Law gives intuition for why optimizing only part of a workload has a limit. If fraction P of a workload can be sped up by factor S, total speedup is:

`Speedup = 1 / ((1 - P) + P/S)`

Example: 80% of a request's time is spent in a database operation and 20% elsewhere. If the database work becomes 4× faster:

`Speedup = 1 / (0.20 + 0.80/4) = 1 / 0.40 = 2.5×`

Even a 4× improvement to one part produces only 2.5× overall speedup under these assumptions. If the bottleneck moves to another component, measure again.

## 7. Capacity calculation: adding instances

Assume a stateless API instance sustains 400 requests/s while meeting its p95 latency target. Peak demand is 2,400 requests/s. We want 30% spare capacity for bursts and one instance failure.

Required capacity:

`Target = 2,400 × 1.30 = 3,120 requests/s`

Instances required at the measured per-instance capacity:

`ceil(3,120 / 400) = 8 instances`

If one instance must be allowed to fail without violating the target, provision 9 instances or explicitly include N-1 capacity in the calculation. This assumes load is evenly distributed and shared dependencies can support the same throughput. Verify those assumptions with a load test.

## 8. Common scaling patterns

- **Read replicas:** move read traffic away from the primary database, accepting possible replication lag.
- **Caching:** avoid repeating expensive reads; define freshness and invalidation.
- **Queues and workers:** separate slow or bursty work from synchronous user requests.
- **Partitioning/sharding:** distribute large datasets and write load across partitions.
- **CDN:** serve cacheable content near users.
- **Autoscaling:** add/remove instances based on meaningful metrics, with warm-up and cooldown.
- **Load shedding:** reject low-priority work when the system is saturated instead of failing every request.

Each pattern solves a different bottleneck. Do not add a queue to fix a slow indexed query, or add a cache to fix CPU-heavy image processing without first identifying the bottleneck.

## 9. Failure modes introduced by scale-out

1. **Instance failure:** load balancer health checks should remove unhealthy instances.
2. **Uneven load:** long-lived connections or sticky sessions can overload one instance.
3. **Shared dependency overload:** more app instances increase DB/cache/third-party traffic.
4. **Cold start:** new instances may need time to load code, warm caches or establish pools.
5. **Autoscaling lag:** traffic can spike faster than instances start.
6. **State leakage:** local files or in-memory sessions disappear when an instance is replaced.
7. **Retry amplification:** clients retry failed requests and increase offered load.

A scalable service needs bounded queues, deadlines, retries with backoff and jitter, graceful shutdown, readiness checks and observability.

## 10. Practical lab: stateless API

Build a tiny API with two application processes. Store user sessions in a shared Redis instance or use signed tokens. Route requests alternately to both processes. Verify that login on instance A is followed by a valid request on instance B.

Suggested test cases:
- login, then route to another instance;
- restart one app instance;
- restart all app instances while preserving shared state;
- make the session store unavailable;
- expire or revoke a token;
- send 10× traffic and inspect the database connection pool.

Record p50/p95/p99, successful RPS, error rate, CPU, memory, DB connections and queue depth.

## 11. Interview questions and answers

**Q1. Vertical vs horizontal scaling?** Vertical adds resources to one machine; horizontal adds machines and distributes workload. Vertical is simpler; horizontal offers more elastic capacity but introduces distributed coordination and partial failures.

**Q2. Does horizontal scaling always increase throughput linearly?** No. Shared dependencies, coordination, locks, hot partitions, network overhead and uneven routing limit the gain.

**Q3. What does stateless service mean?** Any healthy instance can process a request without relying on client state held only in that instance's local memory.

**Q4. Is JWT automatically better than server-side sessions?** No. JWT can reduce session lookups but makes revocation, token lifetime, claim freshness and key rotation important. Shared sessions can be easier to revoke and update.

**Q5. Why can adding web servers make a database outage more likely?** More web instances may create more DB connections and queries, overwhelming the shared database.

**Q6. When would you keep a monolith on one machine?** When workload and availability needs are modest and operational simplicity is valuable. Scale only when measurements justify complexity.

**Q7. What is a bottleneck?** The resource or component that constrains end-to-end throughput or latency under a particular workload.

**Q8. How do you design for N-1 capacity?** Ensure remaining healthy instances can carry target load after one instance or failure domain is lost; verify shared dependencies also survive.

**Q9. What is the role of a load balancer?** Distribute requests among healthy instances according to routing and health policies; it does not fix an overloaded downstream database.

**Q10. What should trigger autoscaling?** A metric correlated with demand and user impact—such as queue age, CPU, in-flight requests or request rate—plus safeguards for startup time and dependency capacity.

## 12. Assignments with worked solutions

**A.** Each instance handles 250 requests/s. Peak load is 1,500 requests/s. You need 25% headroom and one-instance failure tolerance. How many instances?

Solution: target = 1,500 × 1.25 = 1,875 requests/s. Need ceil(1,875/250) = 8 instances to meet target. To tolerate one failure while maintaining this capacity, provision 9 instances (8 remaining). Assumes even distribution and no shared bottleneck.

**B.** A service stores sessions only in local memory. Explain two ways to make it horizontally scalable.

Solution: move sessions to shared storage, or use signed tokens for suitable session claims. Explain revocation, expiry, key rotation and dependency failure behavior.

**C.** App instances doubled, but throughput did not improve and DB latency doubled. What next?

Solution: inspect query rate, pool wait, DB CPU/IOPS, lock waits, cache hit ratio and connection count. Reduce redundant reads, tune queries/indexes, pool connections and possibly use replicas or caching if read patterns permit.

## 13. Further reading

- [Google SRE Books](https://sre.google/books/) — overload, capacity and reliability.
- [Amazon Builders' Library](https://aws.amazon.com/builders-library/) — production scaling and failure behavior.
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/) — scalability patterns.
- [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) — one implementation of horizontal scaling.
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) — tail behavior in large services.

## 14. Self-check

- [ ] I can explain scale-up and scale-out with real examples.
- [ ] I can identify the bottleneck in a multi-tier architecture.
- [ ] I can explain stateless application instances and where state belongs.
- [ ] I can estimate N-1 instance capacity with headroom.
- [ ] I can explain why horizontal scaling is not linear.
- [ ] I can describe failure modes and metrics to monitor.

**Key takeaway:** scale the bottleneck, not the diagram. Stateless application instances make scale-out easier, but databases, caches, queues and network dependencies still need their own capacity and failure plans.
