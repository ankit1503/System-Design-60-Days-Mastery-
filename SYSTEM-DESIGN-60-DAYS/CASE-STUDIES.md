# System Design Case Study Practice Catalogue

Do not read a complete solution first. Spend 35–45 minutes designing from requirements, then critique your result.

## URL shortener
Create mapping → durable store; redirect → cache → mapping store. Deep dives: collision-resistant IDs, uniqueness, read-heavy cache, expiry, abuse and analytics. Failures: DB/cache outage, hot key, malicious URL, duplicate retry.

## News feed
Publish → persist → distribute post IDs → read and rank. Deep dives: fanout-on-write/read, celebrity users, cursor pagination, ranking freshness and deletion. Failures: worker lag, duplicate fanout, hot celebrity, stale cache.

## Chat application
WebSocket → authenticated message service → persistence → event delivery/push. Deep dives: per-conversation ordering, offline delivery, acknowledgements, presence and group fanout. Distinguish accepted, persisted, delivered and read states.

## Notification platform
Product event → preference/policy → template → provider queue → email/SMS/push provider → callback. Deep dives: priority, retries, provider failover, dedupe and quiet hours. Failures: provider outage, poison message, retry storm and duplicate delivery.

## Photo/video sharing
Signed upload URL → object storage → validation/transcoding worker → metadata/index → CDN. Deep dives: multipart/resume, thumbnailing, ACLs, retention and cache invalidation. Failures: partial upload, corrupt media, worker crash, stale CDN object.

## Ride-hailing dispatch
Driver location → geospatial index → rider request → candidate search → offer/match → trip state machine. Deep dives: H3/geohash, location freshness, fairness, surge and idempotent transitions. Failures: stale location, duplicate acceptance, two riders assigned to one driver.

## E-commerce checkout and inventory
Cart → price/availability validation → inventory reservation → payment authorization → order confirmation → fulfilment. Deep dives: reservation TTL, oversell prevention, idempotency, Saga and reconciliation. A timeout does not prove payment failed.

## Payment ledger
Authenticated request → idempotency lookup → validation → balanced immutable ledger entries → event → provider reconciliation. Deep dives: double-entry, transaction isolation, audit, refunds and disputes. Never model money movement as one mutable boolean.

## Search autocomplete
Prefix query → candidate retrieval → ranking → authorization/filtering → response. Deep dives: trie/FST vs search engine, popularity, personalization, freshness and hot prefixes.

## Metrics/log ingestion
Agents → regional collectors → partitioned log → stream aggregation → time-series/object storage → query API. Deep dives: cardinality, batching, compression, retention and backpressure.

## Cloud file sync
Client change log → delta transfer → metadata service → object storage → device notification. Deep dives: version vectors, conflict copies, tombstones, chunking and offline edits.

## ML inference platform
Request/auth → model routing → preprocessing → inference workers → postprocessing. Deep dives: batching, GPU scheduling, model registry, canary/shadow, autoscaling and feature freshness.

## RAG assistant
Document ingestion → parse/chunk → embed → vector/metadata index → retrieve/rerank → context assembly → LLM → validate/cite. Deep dives: hybrid retrieval, tenant isolation, freshness, evaluation, prompt injection and cost.

## Collaborative editor
Client operations → gateway → ordering/merge algorithm → durable operation log → snapshots → broadcast. Deep dives: OT vs CRDT, presence, reconnect, compaction and offline edits.

## Review checklist
1. Top user journeys and 3–5 critical NFRs?
2. Average/peak traffic and dominant assumptions?
3. APIs and data access patterns?
4. Source of truth vs derived data?
5. Synchronous vs asynchronous operations?
6. Failure behaviour for every dependency?
7. Duplicate, data-loss and unauthorized-access protection?
8. Monitoring and alerting?
9. What changes at 10x and 100x scale?
