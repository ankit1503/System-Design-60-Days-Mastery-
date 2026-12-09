# Day 31 — Resilience Patterns: Timeouts, Retries, Circuit Breakers and Bulkheads

**Learning outcome:** Explain the architecture pattern, its guarantees, trade-offs, operational risks and interview use cases.

## 1. Partial failure is normal

A remote dependency can be slow, unreachable, overloaded or return errors while the caller remains healthy. A resilient service limits the impact and preserves its most important functions.

## 2. Timeouts and deadlines

A timeout bounds how long one call waits. A deadline is the end-to-end time budget. If an API has 800 ms total budget, do not give every downstream call 800 ms independently. Propagate remaining time and leave time to serialize and respond.

Timeouts should be based on observed latency distributions and user requirements. Too short causes false failures; too long holds resources and increases queueing.

## 3. Retries with backoff and jitter

Retry transient failures only. Exponential backoff increases wait between attempts; jitter randomizes timing so clients do not retry in lockstep. Bound attempts and total retry budget. Do not retry non-idempotent operations without idempotency protection.

## 4. Circuit breaker

States:
- Closed: calls pass through; failures are counted.
- Open: calls are rejected/fallback quickly after threshold.
- Half-open: limited probes test recovery.

Circuit breakers prevent repeatedly calling a failing dependency. They do not fix the dependency and require sensible thresholds, metrics and recovery behavior.

## 5. Bulkhead

Separate resource pools for independent dependencies or workloads so one slow subsystem cannot consume all threads/connections. Bulkheads limit blast radius but reduce shared capacity; size them from workload and latency.

## 6. Graceful degradation and load shedding

When overloaded, preserve critical paths and shed optional work. For example, checkout may continue while recommendation widgets are disabled. Do not degrade security or financial correctness.

## 7. Interview questions

1. Why retries can make outage worse? They multiply offered load.
2. Why jitter? Avoid synchronized retry bursts.
3. Circuit breaker vs retry? Retry repeats an operation; breaker suppresses calls to a failing dependency.
4. What is bulkhead? Isolated capacity pools.
5. Why deadlines? Prevent downstream work from outliving the caller's useful time budget.

## 8. Exercise and answer

Recommendation service takes 5 seconds, checkout budget is 700 ms. **Answer:** set short deadline for recommendation, use bounded isolated pool and circuit breaker; checkout should proceed without recommendations if product policy allows. Propagate cancellation and measure fallback rate.

## Further reading
- [AWS Builders' Library: Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Google SRE: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
