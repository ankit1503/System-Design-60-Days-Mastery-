# Authoritative References and Further Reading

This course should be grounded in primary documentation, original papers and engineering books. Use secondary articles to build intuition, then verify technical claims against the primary source. The links below are a curated research library; no single website is sufficient for all 60 topics.

## System design and architecture
- [System Design Primer (open source)](https://github.com/donnemartin/system-design-primer) — broad topic map, scaling fundamentals and interview practice.
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/) — architecture patterns, workload design and trade-offs.
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) — operational excellence, security, reliability, performance and cost.
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework) — system design and operational quality guidance.
- [Martin Fowler — Patterns of Distributed Systems](https://martinfowler.com/articles/patterns-of-distributed-systems/) — detailed pattern explanations.
- [Architecture of Open Source Applications](https://aosabook.org/en/) — real systems and implementation architecture.

## Reliability, SLOs and production operations
- [Google SRE Books](https://sre.google/books/) — SRE principles, SLOs, monitoring, incidents and reliability.
- [Google SRE Workbook](https://sre.google/workbook/) — practical SLOs, monitoring and operations.
- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) — monitoring principles and alerting.
- [Amazon Builders' Library](https://aws.amazon.com/builders-library/) — real production practices.
- [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) — retry safety and overload behavior.
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html) — reliability design and recovery.

## Distributed systems foundations and research papers
- [Designing Data-Intensive Applications](https://dataintensive.net/) — book reference for storage, replication, partitioning and stream processing.
- [Raft: In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf) — consensus and replicated logs.
- [Google MapReduce paper](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/) — distributed batch processing.
- [Google File System paper](https://research.google/pubs/the-google-file-system/) — distributed file storage.
- [Bigtable paper](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/) — distributed structured storage.
- [Spanner paper](https://research.google/pubs/spanner-googles-globally-distributed-database/) — globally distributed database design.
- [Dynamo paper](https://www.amazon.science/publications/dynamo-amazons-highly-available-key-value-store) — availability-oriented key-value storage.
- [Little's Law original publication reference](https://doi.org/10.1287/opre.9.3.383) — queueing relationship used in capacity and performance analysis.

## Databases, storage and search
- [PostgreSQL documentation](https://www.postgresql.org/docs/current/) — SQL, indexes, transactions, isolation, replication and query plans.
- [MySQL documentation](https://dev.mysql.com/doc/) — relational database behavior and operations.
- [Redis documentation](https://redis.io/docs/latest/) — data structures, caching, persistence and clustering.
- [Apache Kafka documentation](https://kafka.apache.org/documentation/) — topics, partitions, producers, consumers and delivery semantics.
- [Elasticsearch documentation](https://www.elastic.co/guide/index.html) — search indexing and query behavior.
- [Cassandra documentation](https://cassandra.apache.org/doc/latest/) — partitioning and distributed wide-column storage.

## APIs, security and identity
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — HTTP methods, status codes and semantics.
- [Fielding REST dissertation](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) — REST architectural constraints.
- [OAuth 2.0 RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — authorization framework.
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html) — identity layer on OAuth 2.0.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — application security implementation guidance.
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/) — API threat categories.

## Observability, deployment and infrastructure
- [OpenTelemetry documentation](https://opentelemetry.io/docs/) — traces, metrics and logs instrumentation.
- [Kubernetes documentation](https://kubernetes.io/docs/home/) — orchestration, health checks, scaling and deployments.
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs) — infrastructure as code.
- [Prometheus documentation](https://prometheus.io/docs/introduction/overview/) — metrics collection and alerting.

## Performance and capacity
- [Washington University performance concepts reading](https://courses.cs.washington.edu/courses/csep590a/18au/readings/Performance%20Concepts.pdf) — response time, throughput, utilization and queueing concepts.
- [Little's Law and fundamental laws of computer system performance](https://homes.cs.washington.edu/~lazowska/qsp/Images/Chap_03.pdf) — rigorous treatment of the relationship between throughput, time and concurrency.
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) — tail latency in large distributed systems.

## How references should be used in each chapter
1. Cite the exact chapter, paper, RFC or documentation page next to the concept it supports.
2. Distinguish a general distributed-systems principle from a vendor-specific product guarantee.
3. Verify version-sensitive configuration and behavior against current official documentation.
4. Never copy a source chapter. Explain concepts in original words, add a worked example, and state limitations.
5. Where a paper or book is paywalled, link to its official bibliographic page and do not reproduce its content.
