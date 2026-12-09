# Day 47 — Classic Design: News Feed and Twitter Timeline

**Learning outcome:** Translate product requirements into APIs, data models, architecture, capacity estimates, failure handling and trade-offs.

## 1. Requirements

Users publish posts, follow accounts, view a personalized feed, paginate, like/comment and receive moderation/deletion updates. Clarify ranking, freshness, privacy, follower scale and feed latency.

## 2. Core data

Users, follows, posts, media metadata, feed entries and engagement events. Follow graph is a high-read relationship store; posts are durable source data; feed entries are derived and rebuildable.

## 3. Fanout strategy

Fanout-on-write pushes post IDs into followers' feed stores; fast reads but expensive writes for celebrities. Fanout-on-read fetches posts from followed accounts at request time; cheap writes but expensive reads. Hybrid handles normal users via push and high-fanout accounts via pull.

## 4. Architecture

```mermaid
flowchart LR
 P[Post API] --> DB[(Post DB)]
 P --> E[(Event stream)]
 E --> F[Fanout workers]
 F --> FEED[(Feed store)]
 U[Feed API] --> FEED
 U --> R[Ranker]
 R --> C[Client]
```

Media bytes belong in object storage/CDN. Ranking can use cached features and asynchronous precomputation. Authorization/moderation must be enforced at read time even if feed entries are precomputed.

## 5. Pagination and consistency

Use cursor pagination with stable ordering (score/time plus unique ID). Feed is usually eventually consistent; define freshness target. Deletions and unfollows must invalidate or filter stale entries.

## 6. Interview follow-ups

- Celebrity with 50M followers? Pull or hybrid fanout; do not synchronously push to all.
- Feed ranking? Candidate generation, feature retrieval, ranker and filtering.
- How avoid duplicate feed entries? Stable post ID and idempotent fanout.
- How support backfill? Replay events into derived feed store.
- What is source of truth? Post/follow data; feed cache is derived.

## Exercise and answer

A user follows 5,000 accounts and opens feed. **Answer:** precomputed feed for read latency, cursor pagination and ranking; celebrity posts merged at read time; cache first page and use async fanout with dedupe.

## Further reading
- [Twitter engineering: scaling timelines](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2017/scaling-the-twitter-timelines)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
