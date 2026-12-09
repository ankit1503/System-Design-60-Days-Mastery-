# Day 03 — Performance, Availability and Reliability: Latency, Throughput, Concurrency and Tail Behavior

> **Chapter objective:** By the end of this chapter, you should be able to measure a service, explain why it becomes slow under load, estimate concurrency, interpret latency percentiles, find a bottleneck, and defend a performance design in a system-design interview.

## 1. The problem performance engineering solves

Imagine a food-delivery app. One user taps **Place order** and sees a response in 120 ms. That sounds fast. Now imagine 30,000 users do the same thing during a sale. The API begins responding in 2 seconds, then 8 seconds, and eventually requests time out.

The code may not have changed. The workload changed.

Performance engineering is the discipline of understanding how a system behaves as work arrives, how much work it can complete, how long users wait, and where resources become saturated. It is not simply “make the code faster.” It includes:
- defining what a user considers fast;
- measuring the complete request, not just one function;
- separating time spent doing work from time spent waiting;
- understanding load, concurrency and resource limits;
- finding the bottleneck using evidence;
- choosing improvements that fit the workload and the product's latency target.

A system can have high throughput but poor latency. It can have low average latency but terrible p99 latency. It can have many threads but low throughput because those threads are waiting on a database. These are different problems and need different fixes.

## 2. Vocabulary: do not mix these measurements

### 2.1 Latency / response time

**Latency** is the time between an operation being initiated and its result being observed. For a user-facing HTTP request, response time is commonly measured from the client sending the request until the client receives the response.

Example: the client sends a request at 10:00:00.000 and receives the response at 10:00:00.180. End-to-end response time is 180 ms.

Be precise about the measurement boundary:
- client-observed latency includes network travel and client-side effects;
- server latency may begin after the request reaches the server;
- database query duration covers only the database operation;
- a function's execution time excludes time waiting in upstream queues.

Do not compare measurements with different boundaries as if they were equivalent.

### 2.2 Service time versus waiting time

A request's total time can be decomposed:

`Response time = Queueing time + Service time + Network/other overhead`

- **Queueing time:** time waiting for a worker, connection, CPU slot, lock, database connection or downstream service.
- **Service time:** time actively spent processing the request at the measured component.
- **Network/other overhead:** serialization, TLS, network transit, scheduling and client processing, depending on the measurement boundary.

Example: a request spends 3 ms waiting for a worker, 12 ms executing application code, 45 ms waiting for a database response and 5 ms serializing the result. The observed server time is about 65 ms. Optimizing 12 ms of application code by 50% saves only 6 ms. If the database wait is caused by a missing index, that is likely the more valuable investigation.

### 2.3 Throughput

**Throughput** is the amount of completed work per unit of time.

For web APIs, it is often measured in requests per second (RPS) or queries per second (QPS). For other workloads, use messages/second, transactions/second, bytes/second, images/second or jobs/minute.

Do not confuse:
- **offered load / arrival rate:** how quickly clients send work;
- **completed throughput:** how quickly the system successfully completes work;
- **error rate:** how much offered work fails;
- **goodput:** useful successful work, excluding retries, duplicates or protocol overhead.

If clients offer 5,000 requests/s but the service completes 3,000 successful requests/s and rejects 2,000, the completed successful throughput is 3,000/s. Reporting only incoming RPS would hide the overload.

### 2.4 Concurrency

**Concurrency** is the number of operations that are in progress at the same time.

A request can be concurrent with another request while waiting on I/O, even if it is not actively using the CPU. Concurrency is not the same as CPU parallelism:
- concurrency: multiple tasks are in progress during overlapping time intervals;
- parallelism: multiple tasks are executing at the same instant on different execution resources.

A service with 100 concurrent requests may have 4 CPU cores and many requests waiting on network or database I/O.

### 2.5 Utilization and saturation

**Utilization** is the fraction of a resource's capacity currently in use. CPU utilization is one example, but also measure database connection pools, worker pools, disk I/O, network bandwidth, queue slots and memory.

**Saturation** means demand exceeds the immediately available capacity and work starts waiting, queueing or being rejected. A CPU at 70% can coexist with a saturated database connection pool. Always measure the resource relevant to the request path.

## 3. The three measurements are connected: Little's Law

Little's Law is one of the most useful relationships in performance and capacity planning:

`L = λ × W`

Where:
- `L` = average number of items in the system (in-flight requests, including waiting and processing);
- `λ` = average arrival/completion rate for a stable system (requests per second);
- `W` = average time each item spends in the system (seconds).

In a stable system, long-run arrival and completion rates match. If work arrives faster than it can be completed for a sustained period, the queue grows and the system is not in a stable steady state.

### Worked example 1: estimate concurrency

A service completes 800 requests per second. The average end-to-end response time is 150 ms.

1. Convert milliseconds to seconds: 150 ms = 0.150 s.
2. Apply Little's Law: L = 800 requests/s × 0.150 s.
3. L = 120 requests.

So the system has about 120 requests in flight on average across the measured boundary.

This does **not** mean you need exactly 120 threads. Some requests wait on I/O, some use CPU, and the runtime may use asynchronous I/O. It tells you the average in-flight population, not the implementation's thread count.

### Worked example 2: latency rises, concurrency rises

Suppose the completed rate stays near 800 requests/s, but average response time increases from 150 ms to 600 ms.

- Before: L = 800 × 0.15 = 120 in-flight requests.
- After: L = 800 × 0.60 = 480 in-flight requests.

Four times as many requests are now occupying resources. Even though throughput did not increase, the service may need four times as many open request contexts, connections or memory buffers. This is why slow dependencies can exhaust resources.

### Important assumptions and correct use

Little's Law is a long-run relationship for a stable system. Use consistent boundaries and units. Do not multiply an arrival rate measured at the API gateway by a latency measured only inside a database and call the result total API concurrency. The population, rate and time must refer to the same system boundary.

For deeper treatment, see the performance concepts reading from the University of Washington and the queueing-theory chapter linked in [References](../REFERENCES.md).

## 4. Latency percentiles: why averages are not enough

Imagine 100 requests:
- 50 complete in 40 ms;
- 45 complete in 100 ms;
- 4 complete in 300 ms;
- 1 completes in 3,000 ms.

The mean is pulled upward by the slow request. The median (p50) describes the middle observation, but it does not tell you how bad the slow tail is.

Common percentiles:
- **p50:** half of requests are at or below this latency;
- **p90:** 90% are at or below this latency;
- **p95:** 95% are at or below this latency;
- **p99:** 99% are at or below this latency;
- **p99.9:** 99.9% are at or below this latency.

A p99 of 500 ms means approximately 99% of measured requests finished within 500 ms and 1% took longer, for the chosen measurement window and population. It does not mean every request takes 500 ms.

Example service objective:
- p50 below 80 ms;
- p95 below 180 ms;
- p99 below 350 ms.

Averages can look healthy while a meaningful subset of users experiences timeouts. Tail latency matters especially when one user request depends on many downstream operations. Dean and Barroso's paper *The Tail at Scale* explains why rare slow components become important as systems and fan-outs grow.

### A simple percentile chart to reason about

| Percentile | Example latency | Interpretation |
|---|---:|---|
| p50 | 40 ms | Typical middle request |
| p90 | 100 ms | 9 in 10 requests finish by here |
| p95 | 180 ms | 19 in 20 finish by here |
| p99 | 500 ms | 99 in 100 finish by here |
| p99.9 | 1,400 ms | 999 in 1,000 finish by here |

These values are illustrative, not a universal target. Choose targets from user experience and product needs.

### Why tail latency amplifies in fan-out systems

Suppose an API waits for 20 independent downstream services and must wait for all of them. Even if each dependency is usually fast, the chance that at least one is slow increases with the number of dependencies.

If each dependency has a 1% chance of exceeding a threshold and the events are independent, the chance that at least one of 20 is slow is:

`1 - (1 - 0.01)^20 ≈ 18.2%`

This simplified calculation illustrates why fan-out increases exposure to tail latency. Real dependencies are often correlated, so measure actual traces rather than relying on independence assumptions.

## 5. Queueing and why systems slow near capacity

Think of a supermarket checkout:
- customers arrive at some rate;
- cashiers serve customers at some rate;
- if arrivals briefly exceed service capacity, a line forms;
- if arrivals exceed capacity for a long time, the line grows without bound unless customers leave or the store adds capacity.

The same thing happens in software:
- requests wait for worker threads;
- jobs wait for queue consumers;
- queries wait for database connections;
- tasks wait for CPU;
- writes wait for disk flushes or locks.

### Utilization example

Suppose a worker pool can process 1,000 requests/s at full sustainable service capacity. Incoming traffic is 700 requests/s. Approximate utilization is 70% if service demand is evenly distributed and the capacity model is valid.

At 950 requests/s, utilization is about 95%. A small traffic burst or a few slow requests can create a queue. At 1,100 requests/s, the arrival rate exceeds the stated service capacity by 100/s, so backlog grows by roughly 100 requests every second while the overload continues.

A queue delays the moment of rejection; it does not create more processing capacity.

### What to monitor

- offered RPS and successful completed RPS;
- queue depth and oldest-message age;
- worker-pool busy count and available count;
- database connection-pool wait time;
- CPU, memory, disk and network saturation;
- request latency percentiles and timeout rate;
- retry rate and downstream error rate.

A growing queue with flat throughput is a strong sign that work is arriving faster than it is being drained.

## 6. The request path: where does latency come from?

A single HTTP request may travel through multiple components:

```mermaid
flowchart LR
  C[Client] --> N[Network / TLS]
  N --> G[Gateway]
  G --> A[Application]
  A --> R[Redis / Cache]
  R -->|miss| D[(Database)]
  D --> A
  A --> X[External dependency]
  X --> A
  A --> C
```

Each network hop and queue can add latency. A cache hit may be fast, while a cache miss reads the database. A database may be fast in isolation but slow when waiting for a connection. An external dependency may be slow only in one region.

Use distributed tracing to inspect a representative slow request. Ask:
1. Which span consumed the most wall-clock time?
2. Was that time active work or waiting?
3. Did the request retry?
4. Was the dependency slow for all requests or only one key/tenant/region?
5. Did the slow request hold scarce resources while waiting?

Do not optimize a component simply because it is easy to change. Optimize the component that contributes materially to the user-visible delay.

## 7. A practical performance measurement lab

The following script measures elapsed time for repeated local operations and reports percentiles. It is intentionally small so you can understand every line. It is not a production load-testing tool.

```python
import statistics
import time

def percentile(values, p):
    """Nearest-rank percentile. p is between 0 and 100."""
    ordered = sorted(values)
    if not ordered:
        raise ValueError("values cannot be empty")
    index = max(0, min(len(ordered) - 1,
                       int((p / 100) * len(ordered) + 0.999999) - 1))
    return ordered[index]

def operation():
    # Replace this with a real local operation:
    # a function call, SQL query, serialization, etc.
    total = sum(range(1000))
    return total

samples_ms = []
for _ in range(10_000):
    start = time.perf_counter()
    operation()
    elapsed_ms = (time.perf_counter() - start) * 1000
    samples_ms.append(elapsed_ms)

print("mean:", round(statistics.mean(samples_ms), 3), "ms")
for p in (50, 90, 95, 99, 99.9):
    print(f"p{p}: {percentile(samples_ms, p):.3f} ms")
```

### Lab tasks

1. Replace `operation()` with a database query against a local test database.
2. Run with a warm cache and then a cold cache.
3. Add an artificial 20 ms delay to 1% of operations. Observe what happens to p99 and p99.9.
4. Run two versions: one serial loop and one concurrent workload. Record throughput and percentiles.
5. Repeat each run at least three times and record machine, runtime, data size and command. Avoid comparing results from different environments as if they were controlled experiments.

### A tiny Little's Law calculator

```python
def in_flight_requests(throughput_per_second, average_latency_ms):
    latency_seconds = average_latency_ms / 1000
    return throughput_per_second * latency_seconds

print(in_flight_requests(800, 150))  # 120.0
print(in_flight_requests(800, 600))  # 480.0
```

## 8. Common performance mistakes

1. **Reporting only average latency.** Always inspect percentiles and the error rate.
2. **Confusing offered load with completed throughput.** Rejected or timed-out requests are not successful work.
3. **Ignoring queueing.** A function can be fast while requests wait seconds for a connection.
4. **Increasing thread count blindly.** More threads can increase context switching, memory usage and downstream pressure.
5. **Retrying without limits.** Retries can amplify overload; use deadlines, retry budgets, backoff and jitter.
6. **Benchmarking unrealistic data.** A tiny in-memory dataset may hide index, cache and disk behavior.
7. **Changing several variables at once.** You will not know which change caused the result.
8. **Optimizing the wrong boundary.** A 2 ms function improvement is irrelevant if the request spends 400 ms waiting on a remote service.

## 9. Interview problem: diagnose a slow API

**Interviewer:** An endpoint normally responds in 100 ms. During a sale, p50 is 120 ms but p99 becomes 4 seconds. CPU is only 45%. What would you investigate?

**Strong answer:**
1. Confirm the metric boundary and compare client-observed and server-side latency.
2. Inspect p50/p95/p99 and errors over time; split by route, region, tenant and cache-hit status.
3. Inspect distributed traces for slow requests and compare queue time with service time.
4. Check database connection-pool wait, slow queries, locks, cache misses and external dependency latency.
5. Check offered RPS versus successful throughput and queue depth.
6. Inspect retries and timeout amplification.
7. Form a hypothesis, change one thing, and run a repeatable load test.

**Possible root causes and evidence**

| Suspected cause | Evidence to look for | Possible action |
|---|---|---|
| DB connection pool exhausted | pool wait rises; DB may not show high CPU | fix connection leaks, tune pool, reduce DB work |
| Missing/inefficient index | slow query plan and high rows scanned | add a workload-appropriate index |
| Cache stampede | many simultaneous misses for same key | request coalescing, TTL jitter, stale-while-revalidate |
| Slow external service | one downstream span dominates | deadline, isolation, fallback only if safe |
| Worker queue saturation | queue time and depth rise | bound queue, shed load, add workers if downstream can scale |
| Retry storm | attempts per logical request rise | retry budget, exponential backoff and jitter |

Do not choose an action until the evidence supports the hypothesis.

## 10. Interview questions with model answers

**Q1. What is the difference between latency and throughput?**  
Latency is the time one operation takes. Throughput is the amount of completed work per unit time. They are related but not interchangeable: batching can raise throughput while increasing the time an individual item waits.

**Q2. What is concurrency?**  
The number of operations in progress at the same time. It includes operations waiting on I/O, not only CPU execution.

**Q3. State Little's Law.**  
L = λW. Average in-flight population equals average throughput/arrival rate multiplied by average time in the system, provided the system is stable and the measurements use the same boundary.

**Q4. A service handles 2,000 requests/s at 250 ms average latency. Estimate concurrency.**  
2,000 × 0.25 = 500 requests in flight on average.

**Q5. Why is p99 more useful than average for user experience?**  
It reveals the slow tail. Averages can hide a small but meaningful population of users who see very slow responses.

**Q6. Can CPU be low while latency is high?**  
Yes. Requests may wait on network I/O, locks, database connections, disk or a downstream service.

**Q7. What happens when arrival rate exceeds service capacity?**  
The backlog grows. Waiting time and resource consumption rise until work is rejected, clients time out, or the overload ends.

**Q8. Does adding a queue solve overload?**  
No. A queue buffers bursts and decouples producers from consumers, but sustained arrival above processing capacity still grows the queue. Bound it and define backpressure or load shedding.

**Q9. Does increasing thread count always improve throughput?**  
No. It may increase contention, context switching and memory use, or overload downstream dependencies. Measure the bottleneck first.

**Q10. How do you reduce tail latency?**  
Find the source using traces and histograms; reduce queueing and contention; bound fan-out; use deadlines; isolate dependencies; avoid retry storms; and make slow paths predictable. Hedged requests are a specialized option only when duplicate work is safe and capacity permits.

**Q11. What is the difference between service time and response time?**  
Service time is time spent processing at a component; response time includes waiting and other overhead across the defined boundary.

**Q12. What is saturation?**  
Demand has reached or exceeded available capacity, causing queueing, rejection or resource exhaustion.

**Q13. How do you design a benchmark?**  
Use representative data and traffic mix, warm up, state offered load, run long enough to observe steady state, record percentiles/errors/throughput/resource metrics, repeat runs and document the environment.

**Q14. What is coordinated omission?**  
A closed-loop load generator waits for a response before sending the next request. When the system slows, the generator also sends fewer requests, potentially hiding the latency that would have occurred under a fixed external arrival rate. Use an appropriate open-loop model for the workload being tested.

**Q15. When is batching useful?**  
When per-item overhead is high and a small wait to collect a batch is acceptable. It often improves throughput but can increase per-item latency and memory use.

## 11. Assignments with worked solutions

### Assignment A — Estimate concurrency

A service completes 1,500 requests/s at 80 ms average latency. Estimate average in-flight requests.

**Solution:** 80 ms = 0.08 s. L = 1,500 × 0.08 = **120 requests**.

### Assignment B — Estimate overload backlog

A queue receives 1,300 jobs/s. Workers complete 1,000 jobs/s. Assume this lasts for 45 seconds and ignore retries and drops. How much does the backlog grow?

**Solution:** net growth = 1,300 − 1,000 = 300 jobs/s. Growth over 45 seconds = 300 × 45 = **13,500 jobs**.

### Assignment C — Diagnose high p99

A service has p50=70 ms, p95=110 ms and p99=2,000 ms. CPU is low and DB connection wait is high.

**Solution guide:** the tail is likely dominated by waiting for a scarce database connection or by a subset of slow DB operations. Verify with traces, pool metrics, query plans and per-query histograms. Do not simply add API threads; that could increase pressure on the pool.

### Assignment D — Explain a design trade-off

Would you use a larger batch size to improve throughput?

**Solution guide:** only if the workload benefits from amortized per-item overhead and the additional waiting time fits the latency objective. Measure throughput, p95/p99, memory and failure recovery at several batch sizes. State the chosen operating point.

## 12. Further reading and source notes

- [Performance Concepts — University of Washington reading](https://courses.cs.washington.edu/courses/csep590a/18au/readings/Performance%20Concepts.pdf) — response time, throughput, utilization and queueing foundations.
- [Little's Law and Fundamental Laws — University of Washington](https://homes.cs.washington.edu/~lazowska/qsp/Images/Chap_03.pdf) — formal background and consistent measurement boundaries.
- [The Tail at Scale — Google Research](https://research.google/pubs/the-tail-at-scale/) — why tail latency becomes a system-level concern.
- [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) — monitoring principles.
- [Amazon Builders' Library: Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) — timeout and retry behavior under partial failure.
- See [the course bibliography](../REFERENCES.md) for books, RFCs, product documentation and further research.

## 13. Chapter completion checklist

- [ ] I can define latency, response time, service time, throughput, concurrency, utilization and saturation.
- [ ] I can apply Little's Law and keep units consistent.
- [ ] I can explain p50, p95, p99 and p99.9.
- [ ] I can explain why queueing rises near capacity.
- [ ] I can use traces and metrics to find a slow dependency.
- [ ] I ran the lab and recorded reproducible measurements.
- [ ] I can answer the interview questions without memorizing a script.

**One-sentence takeaway:** performance is a relationship between offered work, available capacity and time spent waiting; measure all three before changing the architecture.


---

# Availability, Reliability, Durability and SLOs

## Availability
Availability is the proportion of time a service is able to provide its intended function. A simple time-based formula is:

`Availability = (Total time - Downtime) / Total time × 100%`

Availability targets are often expressed as “nines.” The following downtime figures are approximate for a 30-day month:

| Availability | Approximate downtime/month |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes 12 seconds |
| 99.95% | 21 minutes 36 seconds |
| 99.99% | 4 minutes 19 seconds |
| 99.999% | 26 seconds |

The target must define what counts as unavailable. A server process being up does not prove that users can complete checkout. Measure availability from the user journey or a meaningful service-level indicator.

## Reliability vs availability vs durability
- **Availability:** can the service respond successfully now?
- **Reliability:** does the system continue to perform correctly over time, including during expected failures?
- **Durability:** once data is acknowledged as committed, is it retained despite failures within the stated guarantee?

A service can be available but unreliable if it returns incorrect answers. A database can be highly available but have weak durability if acknowledged writes can be lost. A durable system can temporarily be unavailable while recovering data safely.

## Failure and recovery
Reliability engineering assumes components fail. Use redundancy across independent failure domains, health checks, timeouts, bounded retries, circuit breakers, bulkheads, backups and tested recovery procedures. Redundancy is useful only when dependencies are also redundant and failover has been tested.

For a two-component serial request path where both components must work, and assuming independent failures, availability is approximately the product of their availabilities. If API availability is 99.9% and database availability is 99.9%, combined availability is 0.999 × 0.999 = 99.8001%. Real failures may be correlated, so this is an illustrative model rather than a universal prediction.

For independent redundant components where either one can serve, idealized availability is `1 - (1-A)^2`. Real systems must account for shared power, network, software bugs, data corruption and failover behavior.

## SLA, SLO and SLI
- **SLI (Service Level Indicator):** the measured quantity, such as successful requests / valid requests or p99 latency.
- **SLO (Service Level Objective):** the target for an SLI over a defined window, such as 99.9% successful requests over 30 days.
- **SLA (Service Level Agreement):** a customer-facing agreement, often with consequences or credits if commitments are missed.

An SLO should define the population, measurement boundary, time window, exclusions and data source. “99.9% uptime” is ambiguous without those details.

## Error budget
If an SLO is 99.9% success, the error budget is 0.1% of eligible requests in the measurement window. Error budgets make reliability a product/engineering trade-off: when the budget is healthy, teams can ship changes; when it is burning too quickly, teams prioritize reliability work.

## Worked example
A service receives 10 million valid requests in a 30-day SLO window and has a 99.95% success objective. Allowed failed requests = 10,000,000 × 0.0005 = 5,000. If it has already failed 4,000 requests, remaining budget is 1,000 failures. This request-based SLI differs from a time-based uptime SLI; do not mix their denominators.

## Interview follow-ups
1. Can a service be available but unreliable? Yes: it may respond consistently with incorrect or stale data.
2. Is five nines always better? No. The cost and operational complexity may exceed user value; set targets based on business impact.
3. How do you measure availability for a checkout flow? Measure successful end-to-end checkout attempts over eligible attempts, with clearly defined exclusions.
4. What is durability? The guarantee that acknowledged data survives defined failure scenarios.
5. Why are independent failure assumptions dangerous? Shared dependencies and common-mode failures make failures correlated.
6. What is an error budget? The allowed unreliability under the SLO, used to balance feature velocity and reliability.

## Practice
A monthly SLO is 99.95% for successful API requests. There are 20 million eligible requests. Calculate the allowed failures.

**Solution:** 20,000,000 × (1 - 0.9995) = 10,000 failed requests.

## Further reading
- [Google SRE Books](https://sre.google/books/) — SLI/SLO/error budgets and reliability practices.
- [Google SRE Workbook](https://sre.google/workbook/) — practical SLO implementation.
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html) — failure recovery and resilience.
