# Day 11 — API Gateway and Rate Limiting

**Chapter standard:** standalone textbook chapter with first-principles explanation, practical system-design context, worked examples, interview questions, exercises and primary references.

## 1. API gateway

An API gateway is a managed entry point for API traffic. Common responsibilities include routing, TLS termination, authentication integration, request validation, quotas, observability, protocol translation and response aggregation.

A gateway should not become a dumping ground for all business logic. Domain rules belong in the owning service. The gateway is also a critical dependency, so deploy it redundantly and keep policies understandable.

## 2. Rate limiting

Rate limiting controls how much work a caller can submit in a period. Goals include abuse prevention, tenant fairness, cost control and protecting downstream capacity.

Define:
- identity key: user, API key, tenant, IP or route;
- limit: requests/bytes/jobs per unit time;
- burst allowance;
- scope: per instance, region or global;
- response: reject, delay, queue or degrade;
- policy when limiter storage is unavailable.

HTTP APIs commonly return 429 Too Many Requests and may include Retry-After.

## 3. Token bucket

A bucket has capacity B tokens and refills at rate r tokens/second. A request costing c tokens is allowed if at least c tokens are available; otherwise it is rejected or delayed.

This permits bursts up to bucket capacity while enforcing a long-run average rate.

Example: B=100 tokens, r=10 tokens/s. After an empty bucket waits 5 seconds, it gains 50 tokens. A burst of 40 requests can pass, leaving 10 tokens.

Pseudocode:
```text
elapsed = now - last_refill
tokens = min(capacity, tokens + elapsed * refill_rate)
if tokens >= request_cost:
    tokens -= request_cost
    allow
else:
    reject_or_wait
last_refill = now
```

In a distributed implementation, token update must be atomic for a key. Redis Lua scripts or an atomic data-store operation can prevent concurrent requests from spending the same token.

## 4. Leaky bucket

The leaky bucket drains at a fixed rate. Incoming work is queued; if the queue is full, new work is rejected. It smooths bursts into a steadier output rate, but may add queueing delay.

Token bucket allows bounded bursts; leaky bucket smooths output. Neither is universally better.

## 5. Fixed and sliding windows

- Fixed window: count requests in fixed time intervals. Simple, but callers can burst near a boundary.
- Sliding log: record each request timestamp; accurate but memory-heavy.
- Sliding window counter: approximate a moving window using current and previous bucket counts.
- Token bucket: smooth long-term rate with burst allowance.

## 6. Distributed rate limiting

If 10 API instances each enforce 100 requests/s locally, the fleet may allow 1,000 requests/s. If the intended limit is global 100 requests/s, coordinate state or allocate local quotas from a central budget.

Options:
- centralized atomic counter/token state (stronger global control, extra latency/dependency);
- partitioned quota leases (lower request overhead, bounded overshoot);
- local per-instance limits (simple, but total allowance scales with instance count).

Decide whether the limit must be exact or approximate and whether to fail open or closed when the limiter store is unavailable.

## 7. Gateway architecture

```mermaid
flowchart LR
 C[Client] --> G[API Gateway]
 G --> AUTH[AuthN/AuthZ]
 G --> RL[Rate limiter]
 G --> S1[Orders]
 G --> S2[Catalog]
 G --> OBS[Telemetry]
```

## 8. Interview questions

1. Token bucket vs leaky bucket? Token bucket allows controlled bursts; leaky bucket smooths output at a fixed rate.
2. Why is fixed window weak? A caller can use the end of one window and start of the next to create a near-double burst.
3. Why can per-instance limits be wrong? Fleet-wide allowed traffic changes with instance count.
4. Should rate limiting be at gateway or service? Gateway is useful for broad policy; services may enforce domain-specific limits close to scarce resources.
5. What if Redis is down? Choose fail-open or fail-closed based on risk, add local fallback and protect the dependency.
6. How limit expensive operations? Weighted token cost, concurrency limit or separate quota by operation.

## 9. Assignments with worked answers

**A.** A token bucket capacity is 60, refill is 5 tokens/s, and it is empty. How long to refill to 40 tokens?  
**Answer:** 40 / 5 = 8 seconds.

**B.** Ten instances each allow 100 RPS locally. What is the theoretical aggregate?  
**Answer:** 1,000 RPS, assuming even use. This is not a global 100 RPS limit.

**C.** A fixed-window limit is 100 requests/minute. What boundary issue exists?  
**Answer:** A client can send 100 just before a boundary and 100 immediately after, nearly 200 in a short interval. Sliding-window or token-bucket approaches reduce this burst.

## Further reading
- [RFC 6585 — 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585)
- [Envoy rate limit concepts](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting)
- [Redis rate limiter patterns](https://redis.io/learn/howtos/ratelimiting)

## Self-check
- [ ] I can implement token bucket logic.
- [ ] I can compare token bucket, leaky bucket and sliding windows.
- [ ] I can reason about local vs global quotas.
- [ ] I can define fail-open/fail-closed behavior.
