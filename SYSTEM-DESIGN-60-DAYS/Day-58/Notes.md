# Day 58 — Classic Design: Metrics, Monitoring and Logging System

**Learning outcome:** Design a production-style system from requirements, APIs, data model, architecture, scale estimates, correctness, reliability and operational trade-offs.

## Requirements
Collect metrics/logs from services, ingest at high throughput, query dashboards, alert on thresholds/SLOs, retain data and support access controls. Separate operational telemetry from security/audit logs.

## Ingestion architecture
Agents batch and compress events; gateway authenticates and validates; broker buffers bursts; consumers partition by tenant/time/metric; storage uses time-series or columnar formats; query API serves dashboards; alert evaluator runs rules.

```mermaid
flowchart LR
 A[Agents] --> G[Ingest gateway]
 G --> Q[(Durable stream)]
 Q --> P[Processors]
 P --> TS[(Time-series store)]
 P --> LS[(Log store)]
 TS --> D[Dashboards]
 LS --> D
 D --> AL[Alert evaluator]
```

## Cardinality and labels
Metrics labels should be bounded. Unique request IDs/user IDs as labels can explode series count. Put high-cardinality details in logs/traces. Use histograms for latency distributions; do not average percentiles across hosts.

## Retention and downsampling
Keep high resolution for a short window, aggregate/downsample for longer periods. Define sampling and loss policy. Audit logs may require immutable retention and stricter access controls.

## Alerting
Alert on symptoms and SLO burn; route actionable pages. Add deduplication, grouping, silencing and runbooks. Monitor ingestion lag, dropped samples, queue age, query latency and storage growth.

## Interview follow-ups
- How ingest millions/sec? Batch, partition, durable broker, horizontal consumers and backpressure.
- Why label cardinality dangerous? Each unique label set creates a time series and storage/index cost.
- Metrics vs logs vs traces? Aggregates, detailed events, cross-service causal path.
- How retain 1 year? Downsampling/compression, tiered storage and retention policies.
- How prevent telemetry outage? Buffer locally/queue, bound disk, prioritize signals and monitor drops.

## Exercise and answer
Ingest 2M samples/s, 16 bytes/sample raw. **Answer:** raw payload rate is 32 MB/s, about 2.76 TB/day before labels, indexes, replication and compression. Batch/compress, estimate realistic storage overhead and design retention/downsampling.

## Further reading
- [Prometheus documentation](https://prometheus.io/docs/introduction/overview/)
- [OpenTelemetry](https://opentelemetry.io/docs/)
- [Google SRE monitoring](https://sre.google/sre-book/monitoring-distributed-systems/)
