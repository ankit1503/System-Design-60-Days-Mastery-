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


---

## Advanced chapter: API gateways, quotas and distributed rate limiting

### 1. Gateway responsibilities

~~~mermaid
flowchart LR
  C["Client"] --> G["API gateway"]
  G --> Auth["Authentication"]
  G --> RL["Rate limit / quota"]
  G --> V["Validation / routing"]
  V --> A["Service A"]
  V --> B["Service B"]
  A --> D["Data layer"]
  B --> D
~~~

A gateway can centralize authentication enforcement, routing, request-size limits, rate limiting, TLS policy, protocol translation, and access logs. Avoid putting all business logic into the gateway; domain rules belong in the owning service.

### 2. Rate limiting algorithms

**Fixed window:** Count requests in a fixed time bucket. Simple, but a client can burst around the boundary.

**Sliding log:** Store timestamps of recent requests. Accurate but memory/compute expensive.

**Sliding-window counter:** Combine current and previous bucket counts weighted by elapsed time. Lower memory than a full log, approximate behavior.

**Token bucket:** Tokens refill at a steady rate up to a capacity. A request consumes tokens. It allows controlled bursts while enforcing a long-term rate.

~~~mermaid
flowchart LR
  R["Refill tokens at rate r"] --> B["Bucket with capacity C"]
  B --> Q{"Enough tokens?"}
  Q -->|Yes| A["Consume token; allow"]
  Q -->|No| X["Reject or delay"]
~~~

**Leaky bucket:** Requests enter a queue drained at a fixed rate. It smooths output, but queue length and wait time must be bounded.

### 3. Token bucket worked example

Suppose capacity C = 10 tokens and refill rate r = 2 tokens/second. A client can send a burst of 10 requests when full. If it spends all tokens, it earns 2 tokens each second. After 3 seconds it has 6 tokens, assuming no intervening requests.

The bucket limits sustained average rate while allowing short bursts. It does not mean every arbitrary one-second interval contains at most exactly two requests.

### 4. Distributed rate limiting

If there are five gateway instances and each independently permits 100 requests per minute, a client may receive up to 500 requests per minute if traffic is evenly split. A global quota needs shared coordination or a deliberate allocation strategy.

Options:
- Central atomic counter in Redis or another low-latency store.
- Partitioned counters by client/key.
- Local token allocations leased from a central quota manager.
- Approximate local limits with periodic reconciliation.

Central counters improve global correctness but add latency and a dependency. Local leases reduce per-request coordination but can temporarily exceed strict global limits if unused tokens are stranded or nodes fail.

### 5. Redis atomicity

A naive sequence of GET, check, INCR is racy: two requests can both observe available capacity and both proceed. Use an atomic Lua script or another transactional primitive so read/check/update happens as one operation. Set expiry carefully so old keys do not accumulate.

### 6. Identity and key selection

Rate limit by the correct identity:
- Authenticated user or tenant for product quotas.
- API key for partner quotas.
- IP address as a coarse abuse signal, not the only identity (many users share NAT).
- Route/operation for expensive endpoints.

Do not trust arbitrary X-Forwarded-For values. Derive client IP from a trusted proxy chain.

### 7. Response contract

When rejecting, return 429 and useful rate-limit metadata. Retry-After can tell clients when to retry. Clients should use exponential backoff with jitter and respect server guidance. Avoid retrying immediately, which increases overload.

### 8. Failure policy

If the rate-limit store is unavailable:
- Fail closed for expensive/high-risk operations where abuse would be dangerous.
- Fail open only where availability is more important and a local emergency cap exists.
- Use a bounded local fallback and emit an alert.
- Do not let a dependency outage create an unlimited traffic path.

### 9. Interview questions and solved exercise

**Why is a local per-instance limit not a global quota?** Each instance has independent state; traffic spread across instances multiplies the effective allowance.

**How do you avoid a Redis race?** Use a single atomic operation/script to check and consume capacity, with a key TTL and well-defined time source.

**Design tiered API quotas:** Identify caller by authenticated tenant/API key, define per-route cost, use token buckets for burst/sustained control, store global counters atomically or lease quota blocks to gateways, return 429 with retry guidance, and monitor rejection rate and store latency.
