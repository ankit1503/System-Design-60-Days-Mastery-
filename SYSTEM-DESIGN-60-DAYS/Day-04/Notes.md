# Day 04 — Back-of-the-Envelope Estimation: QPS, Storage and Bandwidth

**Learning outcome:** Apply the topic under interview conditions, show assumptions and units, and defend trade-offs with evidence.

## 1. Why estimate?

Estimation helps choose architecture and find likely bottlenecks before implementation. Interview estimates are not exact predictions; they are transparent approximations. State assumptions, keep units consistent and use ranges when inputs are uncertain.

## 2. Traffic and QPS

Daily active users (DAU) × actions/user/day = daily actions. Divide by 86,400 seconds/day for average rate.

Example: 10 million DAU × 20 API actions/day = 200 million requests/day. Average QPS = 200,000,000 / 86,400 ≈ 2,315. If peak-to-average ratio is 4, peak is about 9,260 QPS.

Peak factor should come from observed traffic patterns or explicit assumption. Read/write ratio helps size databases and caches.

## 3. Storage

`Raw storage = records/day × average bytes/record × retention days`

Example: 50 million events/day × 500 bytes × 365 days ≈ 9.125 TB/year raw. Add indexes, metadata, replication, compression and growth. If replication factor is 3, raw replicated footprint is roughly 27.4 TB before indexes/overhead.

For media, estimate average file size × uploads/day × retention. Separate metadata and blob bytes.

## 4. Bandwidth

`Bandwidth = requests/second × average payload bytes × 8`

Example: 2,000 responses/s × 50 KB × 8 ≈ 800,000 KB/s ≈ 6.4 Gbps (using decimal units). Account for protocol overhead, compression, retries and peak traffic.

## 5. Cache sizing

If a cache serves 90% of 10,000 read QPS, origin receives roughly 1,000 QPS for those reads, ignoring refreshes and bypasses. Cache memory estimate needs hot-key count × average value size plus key/object overhead and fragmentation. Do not equate hit ratio with total latency improvement.

## 6. Concurrency

Use Little's Law: `in-flight = throughput × average latency`. At 5,000 requests/s and 200 ms average latency, average in-flight requests ≈ 1,000. This is not the number of threads; it is the population at the chosen system boundary.

## 7. Compute capacity and headroom

Measure sustainable per-instance throughput at the target latency/error rate. Required instances = ceil(peak demand × headroom / per-instance capacity). Add N-1 failure capacity if one instance/zone must fail without violating the target. Validate DB, cache, queue and network capacity too.

## 8. Estimation checklist

- Users: DAU/MAU, actions/user, active concurrency.
- Traffic: average/peak QPS, read/write ratio, burst profile.
- Data: bytes/record, media size, retention, growth.
- Storage: indexes, replication, backups, compression.
- Network: payload sizes, ingress/egress, CDN hit rate.
- Compute: CPU per request, memory per connection, worker throughput.
- Safety: headroom, failure capacity, regional skew and uncertainty.

## 9. Interview questions

1. Why average QPS not enough? Peaks and bursts determine capacity.
2. Why multiply storage by replication factor? Multiple copies consume space; indexes and backups add more.
3. How estimate bandwidth? Rate × payload bytes × 8, with consistent decimal/binary units.
4. What is peak-to-average? Peak traffic divided by average traffic.
5. Why estimate read/write ratio? It influences cache, replica and database design.

## 10. Assignment with solution

A service has 5M DAU, 30 requests/user/day, peak factor 3, average response 20 KB, stores 2M events/day at 1 KB each for 2 years, replication factor 3.

- Daily requests = 150M.
- Average QPS = 150M/86,400 ≈ 1,736.
- Peak QPS ≈ 5,208.
- Peak response bandwidth ≈ 5,208 × 20 KB × 8 ≈ 833,280 KB/s ≈ 6.67 Gbps.
- Raw event storage = 2M × 1 KB × 730 ≈ 1.46 TB.
- Replicated raw storage ≈ 4.38 TB before indexes, backup and overhead.

All numbers depend on payload/traffic assumptions; write them down.

## Further reading
- [Little's Law and performance fundamentals](https://homes.cs.washington.edu/~lazowska/qsp/Images/Chap_03.pdf)
- [Google SRE Books](https://sre.google/books/)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
