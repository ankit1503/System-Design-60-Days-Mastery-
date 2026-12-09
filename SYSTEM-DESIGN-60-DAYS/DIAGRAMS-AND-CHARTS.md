# Diagrams and Charts Guide

Every daily lesson uses a starter Mermaid flow. Redraw it with actual component names and data flows.

## Request sequence
```mermaid
sequenceDiagram
 participant C as Client
 participant G as Gateway
 participant A as API
 participant D as Database
 C->>G: Request + deadline
 G->>A: Authenticated request
 A->>D: Query / transaction
 D-->>A: Result
 A-->>C: Response
```

## Async event processing
```mermaid
flowchart LR
 A[Service] -->|publish| Q[(Durable broker)]
 Q --> W1[Consumer A]
 Q --> W2[Consumer B]
 W1 --> R[(Read model)]
 W2 --> X[External provider]
 W1 --> DLQ[(Dead letter queue)]
```

## Regional recovery
```mermaid
flowchart TB
 U[Users] --> T[Traffic manager]
 T --> A[Region A]
 T -. failover .-> B[Region B]
 A --> P[(Primary data)]
 P -. replication .-> S[(Standby data)]
 B --> S
```

## Charts to produce
- Offered RPS vs completed RPS: show capacity plateau.
- Offered RPS vs p99 latency: show tail-latency bend near saturation.
- Cache hit ratio vs DB read QPS.
- Replication lag during burst and recovery.
- Queue depth and oldest-message age during consumer outage.
- Storage growth: ingest × retention × replication.
- Cost per successful action, not just cost per server.

**Review every diagram:** label arrows, sync/async boundaries, source of truth, trust boundaries, retries, timeouts, idempotency, failure domains and telemetry.
