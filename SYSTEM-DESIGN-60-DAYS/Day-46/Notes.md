# Day 46 — Classic Design: Distributed Rate Limiter

**Learning outcome:** Translate product requirements into APIs, data models, architecture, capacity estimates, failure handling and trade-offs.

## 1. Requirements

Limit by API key/user/tenant/IP/route. Support burst allowance, sustained rate, distributed deployment, low overhead, configurable policies, accurate enough enforcement and safe failure behavior.

## 2. Algorithm choice

Token bucket permits bursts up to capacity and refills at rate r. Leaky bucket smooths output. Fixed window is simple but boundary-bursty. Sliding log is accurate but stores timestamps; sliding counter approximates moving window.

## 3. Distributed design

A gateway extracts identity and policy. A shared atomic store (e.g. Redis) stores token state or counters. An atomic script calculates refill and consumes tokens. Local quota leases can reduce central calls but allow bounded overshoot.

```mermaid
flowchart LR
 C[Client] --> G[Gateway]
 G --> P[Policy lookup]
 G --> R[(Atomic rate state)]
 R -->|allowed| S[Backend]
 R -->|limited| X[429 response]
```

## 4. Correctness and failure

Define clock source, key TTL, policy updates, multi-region behavior and fail-open/fail-closed. A global strict limit needs coordination; local limits are faster but aggregate across instances. Return Retry-After where meaningful.

## 5. Interview follow-ups

- How handle 1M keys? TTL state, memory sizing, key cardinality controls and partitioning.
- What if Redis is down? Local emergency limiter or fail-closed depending on endpoint risk.
- How prevent boundary burst? Token bucket/sliding window.
- How limit expensive requests differently? Weighted token costs.
- How avoid race conditions? Atomic server-side operation or compare-and-set.

## Exercise and answer

Design 100 requests/minute per tenant across 20 gateway nodes. **Answer:** shared atomic counter/window or token bucket keyed by tenant; local independent counters would permit 2,000/minute. For lower latency use quota leasing with explicit maximum overshoot.

## Further reading
- [Redis rate limiting](https://redis.io/learn/howtos/ratelimiting)
- [Envoy global rate limiting](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting)
