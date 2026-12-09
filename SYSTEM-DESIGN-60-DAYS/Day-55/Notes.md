# Day 55 — Classic Design: Distributed Cache and Key-Value Store

**Learning outcome:** Design a production-style system from requirements, APIs, data model, architecture, scale estimates, correctness, reliability and operational trade-offs.

## Requirements
GET/PUT/DELETE by key, TTL, bounded memory, low latency, availability, replication, eviction and rebalancing. Clarify whether cache can lose data and whether strong consistency is required.

## Partitioning
Hash key to shard or use consistent hashing ring with virtual nodes. Client-side routing reduces proxy hops but requires topology updates; proxy routing centralizes membership and policy. Rebalancing must migrate data safely.

## Replication and consistency
Replicate each partition to N nodes. Define write acknowledgement, read repair, quorum and failover. For a disposable cache, stale/missing entries may be acceptable; for a durable KV store, stronger persistence and consistency requirements change architecture.

## Eviction
LRU/LFU/TTL and admission policies manage finite memory. Hot keys may need replication or local caching. Cache stampede and penetration need request coalescing, negative caching and origin protection.

## Architecture
```mermaid
flowchart LR
 C[Clients] --> R[Router]
 R --> N1[Shard A primary]
 R --> N2[Shard B primary]
 N1 --> N1R[Replica]
 N2 --> N2R[Replica]
 M[Membership service] --> R
```

## Interview follow-ups
- How handle node addition? Consistent hashing/virtual nodes and controlled migration.
- What if primary dies? Promote replica according to quorum/epoch rules.
- How avoid stale primary writes? Fencing/term and reject old epoch.
- How handle hot key? Replicate reads, local cache or split counters.
- How distinguish cache vs durable KV? Persistence, consistency and data-loss guarantees.

## Exercise and answer
A cache node is added to a 100-node ring. **Answer:** consistent hashing moves only the key ranges assigned to the new node/its virtual nodes, rather than remapping all keys; migrate gradually and handle misses during transition.

## Further reading
- [Redis cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Dynamo paper](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html)
- [Consistent hashing](https://en.wikipedia.org/wiki/Consistent_hashing)
