# Day 18 — Caching Strategies: Cache-Aside, Read-Through, Write-Through and Write-Back

**Learning outcome:** Explain cache placement, read/write semantics, freshness, memory policy and failure handling; choose a strategy from workload evidence.

## 1. Why cache?

A cache stores a copy of data closer to the caller or in a faster medium so repeated reads avoid expensive work. A cache can reduce latency, database load and network traffic. It adds a second copy of data, so freshness and invalidation become design problems.

## 2. Cache-aside (lazy loading)

Read path:
1. Application checks cache.
2. On hit, return cached value.
3. On miss, read source of truth.
4. Populate cache with TTL.
5. Return result.

Write path commonly updates the database then invalidates the cache. This keeps the database authoritative. A race can occur if a read loads old data while a write invalidates; use versioning, short TTLs or stronger coordination where required.

## 3. Other patterns

- **Read-through:** cache abstraction loads data from source on miss.
- **Write-through:** write is sent to cache and source synchronously; stronger cache freshness but adds write latency and coordination.
- **Write-back/write-behind:** write cache first and flush asynchronously; fast writes but risks data loss and needs durable buffering/repair.
- **Write-around:** writes go directly to database, bypassing cache; avoids polluting cache with one-time writes, but next read misses.

## 4. Example: product catalog

Product details are read frequently and updated occasionally. Cache-aside is a good fit: GET checks Redis, misses load SQL, writes update SQL then invalidate product key. Search results may use a separate search index and have different freshness semantics.

## 5. Cache hit ratio

`Hit ratio = Cache hits / (Cache hits + Cache misses)`

If 1,000,000 reads have 900,000 hits, hit ratio is 90%. This does not mean latency is 90% lower. Measure hit latency, miss latency, origin load and bytes, and segment by key/tenant.

## 6. Cache design questions

- What is the source of truth?
- What data can be stale, and for how long?
- What is the cache key?
- How is invalidation performed?
- What happens if cache is unavailable?
- What is the memory budget and eviction policy?
- Can a hot key overwhelm the cache or origin?

## 7. Interview questions

1. Why cache? Reduce latency and repeated work.
2. Cache-aside vs read-through? In cache-aside the application coordinates loads; read-through hides loading behind the cache interface.
3. Write-through vs write-back? Write-through updates backing store synchronously; write-back defers persistence and has greater durability complexity.
4. Why write-around? Avoid filling cache with rarely-read writes.
5. What is hit ratio? Fraction of lookups served by cache; it must be interpreted with latency and workload.
6. What if cache fails? Fall back to origin only if origin can handle load; otherwise shed load or serve stale data according to product policy.

## 8. Exercise and solution

A catalog API reads the same product 50,000 times per minute and updates it twice per day. **Solution:** cache-aside with TTL and write-triggered invalidation is a reasonable baseline. For correctness-sensitive price/stock at checkout, revalidate against authoritative inventory/price service rather than trusting a possibly stale product cache.

## Further reading
- [Redis documentation](https://redis.io/docs/latest/)
- [AWS caching strategies](https://aws.amazon.com/caching/)
- *Designing Data-Intensive Applications*, chapter on derived data.
