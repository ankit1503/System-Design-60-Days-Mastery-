# Day 54 — Classic Design: Web Crawler

**Learning outcome:** Design a production-style system from requirements, APIs, data model, architecture, scale estimates, correctness, reliability and operational trade-offs.

## Requirements
Discover URLs, fetch pages politely, deduplicate, obey robots rules and host policies, extract content, store results and feed search indexing. Clarify scope, freshness, depth, languages, file types and legal/ethical restrictions.

## Architecture
```mermaid
flowchart LR
 S[Seed URLs] --> F[(URL frontier)]
 F --> W[Fetch workers]
 W --> R[Robots / host policy]
 W --> H[HTTP fetch]
 H --> P[Parser]
 P --> D[(Seen URL store)]
 P --> F
 P --> C[(Content store)]
 C --> I[Indexer]
```

## Frontier and politeness
Prioritize URLs by host and crawl schedule. Enforce per-host concurrency and delay; honor robots.txt and site terms. Avoid hammering one host. DNS resolution and redirects need limits and SSRF protections.

## Deduplication
Canonicalize URLs carefully (scheme/host normalization, fragments, known tracking parameters). Exact URL dedupe can use hash set/Bloom filter plus durable exact store. Content hashes identify duplicate pages with different URLs.

## Failure handling
Retry transient errors with bounded backoff; classify 4xx/5xx; cap redirects and response size; detect crawl traps/infinite calendars; quarantine malformed content. Store fetch time, status, content hash and next crawl time.

## Interview follow-ups
- How scale frontier? Partition by host/domain, schedule queues and worker pools.
- How avoid duplicate fetch? Durable seen set plus probabilistic prefilter.
- How be polite? Host-based rate limits, concurrency and robots rules.
- How handle changing pages? Recrawl schedule based on freshness/value.
- How prevent SSRF? Restrict private/link-local IPs, validate DNS resolution and redirects, cap response and protocol.

## Exercise and answer
Crawl 100M pages with per-domain politeness. **Answer:** distributed frontier partitioned by registrable domain, scheduler enforces host delay, workers fetch, durable URL dedupe, content hashing, robots cache and async indexing. Use Bloom filter only as optimization.

## Further reading
- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309)
- [Google Search Central — robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
