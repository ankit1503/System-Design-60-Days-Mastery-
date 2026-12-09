# Day 19 — Cache Eviction, Invalidation, Stampedes and Penetration

**Learning outcome:** Explain cache placement, read/write semantics, freshness, memory policy and failure handling; choose a strategy from workload evidence.

## 1. Eviction

Caches have finite memory. When full, they evict entries according to a policy:
- **LRU:** evict least recently used; good when recency predicts reuse.
- **LFU:** evict least frequently used; useful when popularity is stable.
- **FIFO:** evict oldest inserted; simple but ignores access pattern.
- **TTL expiration:** entry expires after a configured duration; TTL is freshness policy, not necessarily an eviction ranking.
- **Random:** low overhead and sometimes effective with large caches.

No policy is universally best. Measure workload distribution and cache churn.

## 2. Invalidation

Invalidation is difficult because a cache contains derived copies of authoritative data. Common strategies:
- invalidate key after database commit;
- update cache after database commit;
- version keys (e.g. product:42:v18);
- short TTL as a safety net;
- event-driven invalidation;
- serve stale while refreshing for non-critical data.

Do not update cache before database commit unless you can roll back or reconcile the cache on transaction failure.

## 3. Cache stampede / thundering herd

A popular key expires and thousands of requests simultaneously miss, all querying the database. Mitigations:
- request coalescing/single-flight: one loader performs refresh; others wait;
- TTL jitter: randomize expiry to avoid synchronized expiration;
- stale-while-revalidate: serve stale value while one worker refreshes;
- pre-warming;
- per-key locks with bounded wait;
- rate-limit origin fetches.

## 4. Cache penetration

Requests for nonexistent keys repeatedly miss and hit the database. Mitigations:
- negative caching with short TTL;
- Bloom filter to test likely existence before DB lookup;
- input validation and abuse limits;
- normalize keys to avoid many equivalent misses.

Negative cache must be invalidated when the object is created.

## 5. Hot keys

One key receives disproportionate traffic. A cache may still be overwhelmed by network/CPU or a single shard. Replicate hot entries, local-cache them, split counters, or use request coalescing. Understand consistency trade-offs when duplicating values.

## 6. Failure policy

If Redis is down, sending every request to SQL can cause a cascading outage. Define a fallback: local bounded cache, stale response, concurrency cap, queue or temporary rejection. Test the fallback under load; “fallback to database” is not automatically safe.

## 7. Interview questions

- What is cache stampede? Concurrent misses for a key create a burst of origin reads.
- What is cache penetration? Repeated misses for nonexistent keys.
- How mitigate hot keys? Replicate/cache locally, split counters, coalesce requests or isolate traffic.
- LRU vs LFU? Recency vs frequency; choose based on access pattern.
- Why add TTL jitter? Avoid synchronized expiration and load spikes.
- Is TTL a consistency guarantee? No; it bounds cache lifetime under assumptions, but invalidation and refresh can still race.

## 8. Exercise and solution

A product key expires at noon and receives 20,000 requests/s. **Solution:** single-flight refresh per key, TTL jitter, stale-while-revalidate where safe, and an origin concurrency limit. Do not let every miss query SQL.

## Further reading
- [Redis eviction policies](https://redis.io/docs/latest/develop/reference/eviction/)
- [Cloudflare cache concepts](https://www.cloudflare.com/learning/cdn/what-is-caching/)
- [Bloom filter overview](https://en.wikipedia.org/wiki/Bloom_filter)
