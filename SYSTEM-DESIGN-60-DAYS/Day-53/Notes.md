# Day 53 — Classic Design: Search Autocomplete and Typeahead

**Learning outcome:** Design a production-style system from requirements, APIs, data model, architecture, scale estimates, correctness, reliability and operational trade-offs.

## Requirements
Return top suggestions for each prefix with low latency. Clarify languages, typo tolerance, personalization, freshness, ranking, safety and query volume.

## Data structures
A trie stores prefixes as paths and can return completions. A compressed trie/FST reduces memory by merging paths. A prefix index in a search engine can use edge n-grams or completion fields. Precompute top-K popular completions per prefix for predictable latency.

## Ranking
Combine popularity, recency, personalization, location/language and quality signals. Keep online query path bounded: retrieve candidates quickly, then rank a small set. Cache popular prefixes.

## Update pipeline
Collect query events, aggregate popularity, filter abuse/private queries, build index offline or incrementally, publish versioned index and swap safely. Avoid exposing sensitive query strings.

## Architecture
```mermaid
flowchart LR
 E[Query events] --> A[Aggregator]
 A --> I[(Prefix index)]
 C[Client] --> API[Autocomplete API]
 API --> I
 API --> R[Ranker]
 R --> C
```

## Interview follow-ups
- Trie vs search engine? Trie/FST for prefix completion; search engine offers richer analysis/ranking but more overhead.
- How update popularity? Stream aggregation and periodic index refresh.
- How avoid expensive deep scans? Precompute top-K at prefix nodes and cap candidate count.
- How handle typo? Fuzzy matching on a bounded candidate set or edit-distance index.
- How protect privacy? Filter sensitive queries and apply access controls/retention.

## Exercise and answer
Design 10 ms p95 autocomplete for popular terms. **Answer:** in-memory prefix/FST index or dedicated completion index, cache hot prefixes, precompute top-K, keep ranking bounded and publish versioned index snapshots.

## Further reading
- [Elasticsearch completion suggester](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-suggesters.html)
- [Lucene FST overview](https://lucene.apache.org/core/)
