# Day 17 — Specialized Storage: Elasticsearch, Time-Series and Object Storage

**Learning outcome:** Understand the storage model, reason from access patterns, calculate the relevant trade-offs and explain the design in an interview.

## 1. One database is rarely ideal for every workload

Different workloads have different access patterns. Relational databases are strong for transactional records; search engines build inverted indexes; time-series systems optimize timestamped measurements; object stores handle large blobs. Polyglot persistence can help, but every additional store adds operational and consistency cost.

## 2. Search engines and inverted indexes

A search engine analyzes text into tokens and builds an inverted index mapping terms to documents. Queries can retrieve matching documents and rank them using relevance signals. Analysis includes tokenization, normalization, stemming/synonyms and language-specific processing.

Elasticsearch is a distributed search/analytics engine built around indexes, shards and replicas. Search indexes are often derived from an authoritative database via events or change-data capture. Search may be eventually consistent with the source of truth.

Avoid using a search index as the only authority for critical transactional invariants unless the system is explicitly designed for that guarantee.

## 3. Time-series databases

Time-series data has timestamps and measurements, often with tags/labels. Design concerns include ingest rate, cardinality, retention, downsampling, compression and time-window queries.

A metric with unbounded labels (for example, unique user ID as a label) can create huge series cardinality. Keep labels bounded; store high-cardinality details in logs or traces.

## 4. Blob and object storage

Object storage stores large objects under keys with metadata. It is suitable for images, videos, backups and documents. It is not a relational database: update semantics, listing, consistency and transactions differ.

Typical upload design:
1. API authenticates and authorizes upload.
2. API issues a short-lived signed upload URL or multipart session.
3. Client uploads directly to object storage.
4. Object-created event triggers validation/transcoding.
5. Metadata database records state and object key.
6. Download uses authorization plus signed URL/CDN.

Use checksums, multipart upload, lifecycle policies, encryption and malware/content scanning as appropriate.

## 5. Choosing storage

| Workload | Candidate | Key concern |
|---|---|---|
| Orders/payments | Relational DB | Transactions and invariants |
| Product search | Search engine | Index lag and relevance |
| Metrics | Time-series DB | Cardinality and retention |
| Videos/images | Object storage | Multipart upload, lifecycle, access |
| Sessions/cache | Key-value store | TTL and eviction |

## 6. Interview questions

- Why not query Elasticsearch for payment balance? Search indexes are derived and generally not the authority for transactional balance invariants.
- What is an inverted index? Term-to-document mapping for efficient text search.
- What is high cardinality in metrics? Too many unique label combinations/series, causing memory and query cost.
- Why store blobs outside SQL? Object storage is optimized for large immutable objects and scale; SQL stores metadata and relationships.
- How handle search index lag? Show indexing status, tolerate eventual freshness, or route critical reads to source of truth.

## 7. Exercise with solution

Design photo upload with search by caption. **Answer:** object storage for image bytes, relational metadata DB for ownership/caption/status, event pipeline to create thumbnails and update search index. The database is authoritative for permissions; search results must be rechecked against authorization before serving.

## Further reading
- [Elasticsearch documentation](https://www.elastic.co/guide/index.html)
- [Prometheus data model](https://prometheus.io/docs/concepts/data_model/)
- [Amazon S3 user guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Google Cloud Storage documentation](https://cloud.google.com/storage/docs)
