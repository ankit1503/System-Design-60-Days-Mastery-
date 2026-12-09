# Day 43 — Fan-out on Write vs Fan-out on Read

**Learning outcome:** Understand the specialized technique, its accuracy/consistency/cost trade-offs and where it belongs in a production design.

## Timeline design
A social feed gathers posts from accounts a user follows, ranks them and paginates results. The main architecture decision is when to combine followed users' posts.

## Fan-out on write (push)
When an author posts, distribute the post ID into followers' feed stores. Reads are fast because the feed is precomputed. Writes are expensive for users with huge follower counts, and storage contains duplicated references.

## Fan-out on read (pull)
When a user opens feed, fetch recent posts from followed accounts and merge/rank them. Writes are cheap, but reads become expensive for users following many accounts.

## Hybrid strategy
Push for ordinary accounts; pull for celebrity/high-fanout accounts. At read time merge precomputed feed entries with fresh celebrity posts. Tune thresholds from measured follower distribution and read/write ratio.

## Consistency and ranking
Feed is often eventually consistent. Use stable cursors, post IDs, ranking features, moderation/deletion propagation and backfill. Avoid offset pagination over changing feeds.

## Interview questions
1. When push? Read-heavy feed, moderate follower counts and low-latency reads.
2. When pull? High write volume or celebrity accounts where fanout is expensive.
3. Why hybrid? Different authors have different fanout costs.
4. What happens on unfollow? Remove/ignore future entries and enforce authorization when reading.
5. How handle delete/moderation? Tombstone and propagate invalidation to feed caches/projections.

## Exercise and answer
A celebrity has 50 million followers. **Answer:** do not synchronously push each post to 50 million feeds. Store celebrity posts separately and merge at read time or asynchronously fan out in controlled batches. Apply rate limits and eventual freshness targets.

## Further reading
- [Twitter engineering: timelines](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2017/scaling-the-twitter-timelines)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
