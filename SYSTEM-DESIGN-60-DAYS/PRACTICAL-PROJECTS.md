# Practical Projects and Capstone

1. **URL shortener:** create/redirect/expire/custom alias; add SQL, key generation, cache, rate limit and async analytics. Test collisions, retries and hot links.
2. **Async order processor:** order API, inventory reservation, payment simulator, queue, outbox/inbox, retries and DLQ. Test duplicate events and worker crash after side effect.
3. **Real-time chat:** WebSocket gateway, durable messages, per-conversation ordering, offline sync and receipts. Test reconnect, duplicate send and stale connection.
4. **Media upload:** resumable upload, object storage, metadata, async thumbnails/transcoding and signed downloads. Test partial upload and checksum mismatch.
5. **Observability pipeline:** structured logs, bounded metrics, trace IDs, dashboards and alerts. Test ingestion outage and cardinality explosion.
6. **RAG/inference service:** document ingestion, chunking, retrieval/reranking/citations or model serving with batching. Test access filtering, stale index and cold start.
7. **Capstone commerce platform:** multi-tenant catalog, cart, checkout, inventory, ledger, notifications and analytics. Include SLOs, capacity estimates, threat model, deployment plan and DR runbook.

**Definition of done:** README runs from a clean checkout; API and invariants documented; unit/integration/failure tests; repeatable load test; diagrams match implementation; trade-offs and known limitations recorded.
