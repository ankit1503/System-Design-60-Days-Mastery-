# Day 20 — Redis, Memcached and CDN Caching in Production

**Learning outcome:** Explain cache placement, read/write semantics, freshness, memory policy and failure handling; choose a strategy from workload evidence.

## 1. Redis

Redis is an in-memory data structure server supporting strings, hashes, lists, sets, sorted sets, streams and other structures. It is commonly used for caching, sessions, counters, queues/streams and coordination primitives. Understand persistence, replication, cluster mode, eviction, latency and memory overhead before treating it as a generic database.

Useful patterns:
- string key with TTL for cached JSON;
- hash for structured session/profile fields;
- sorted set for ranking or time-ordered score collections;
- set for membership;
- atomic scripts for multi-step counters/rate limit updates.

Redis data structures do not remove the need for correct key design, atomicity and failure handling.

## 2. Memcached

Memcached is a simple distributed in-memory key-value cache. It is often attractive for straightforward ephemeral object caching. It does not aim to provide the same rich data structures and persistence/replication feature set as Redis. Simplicity can be a benefit when only basic caching is required.

## 3. CDN cache

CDN caches content at edge locations. Use cache-control headers, immutable versioned assets, correct cache keys and purge/revalidation. Public static assets are ideal. Private user data requires careful cache isolation and usually should not be shared publicly.

## 4. Redis vs Memcached

| Need | Redis | Memcached |
|---|---|---|
| Simple ephemeral key/value | Yes | Yes |
| Rich data structures | Yes | No, basic values |
| Atomic scripts/operations | Richer options | Limited |
| Persistence options | Available | Generally treated as ephemeral |
| Typical fit | Cache + counters/session/structures | Simple object cache |

Evaluate operational maturity, latency, memory behavior, failure semantics and managed service support.

## 5. Production checklist

- Define key naming and TTL policy.
- Estimate memory including key/value/object overhead.
- Monitor hit/miss ratio, evictions, memory fragmentation, CPU, network and command latency.
- Avoid unbounded keys and high-cardinality key explosions.
- Protect against cache stampedes and hot keys.
- Define behavior when cache is unavailable.
- Separate cache data from authoritative business records.
- Restrict network access and credentials; rotate secrets.
- Test failover, backup/restore if persistence matters, and cluster resharding.

## 6. Interview questions

1. When Redis vs Memcached? Redis for richer structures/atomic operations; Memcached for simple ephemeral object caching where simplicity fits.
2. Is Redis always durable? No; durability depends on persistence configuration and replication/acknowledgement semantics.
3. Can cache be source of truth? Only if explicitly designed as durable authoritative storage; ordinary cache design assumes another source of truth.
4. What metrics matter? Hit ratio, latency, evictions, memory, CPU, network, hot keys and origin load.
5. Why not cache every response? Memory, invalidation, staleness, security and low-reuse data can make caching harmful.

## 7. Exercise and solution

Choose storage for (a) login sessions, (b) a simple rendered product object, (c) popular public images, (d) a leaderboard. **Answer:** Redis can support sessions and sorted-set leaderboard; Memcached can cache simple objects; CDN should deliver public images. Validate authorization and use DB as authority for critical account/order facts.

## Further reading
- [Redis documentation](https://redis.io/docs/latest/)
- [Memcached documentation](https://docs.memcached.org/)
- [MDN HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- [RFC 9111 — HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
