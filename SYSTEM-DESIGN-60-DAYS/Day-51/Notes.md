# Day 51 — Classic Design: Ride Sharing and Proximity Service

**Learning outcome:** Design a production-style system from requirements, APIs, data model, architecture, scale estimates, correctness, reliability and operational trade-offs.

## Requirements
Rider requests trip, nearby drivers are found, driver accepts, trip lifecycle is tracked, location updates stream continuously, pricing/payment occurs. Clarify matching radius, location freshness, dispatch fairness, cancellation and peak geography.

## Geospatial design
Drivers periodically send GPS coordinates. Store latest location in a spatial index partitioned by city/geohash region. Query candidate cells around pickup, then exact-distance filter and rank by ETA/availability. Location freshness matters more than raw coordinate precision.

## Matching workflow
1. Rider creates request with idempotency key.
2. Matching service finds nearby eligible drivers.
3. Dispatch sends offer to a small candidate set.
4. Driver acceptance is an atomic state transition.
5. Trip service records assignment and emits events.
6. Location stream updates trip and ETA.

Prevent two riders assigning the same driver using conditional state update/lease and unique active-trip constraint. Matching should not hold a global lock.

## Architecture
```mermaid
flowchart LR
 D[Driver apps] --> L[Location ingestion]
 L --> G[(Geo index)]
 R[Rider app] --> API[Trip API]
 API --> M[Matching]
 M --> G
 M --> Q[(Dispatch queue)]
 Q --> D
 API --> T[(Trip DB)]
```

## Interview follow-ups
- How find nearby drivers? Spatial index candidates + exact distance.
- How handle stale location? Timestamp/TTL and freshness threshold.
- How prevent double assignment? Atomic compare-and-set on driver state/trip.
- How scale city hotspots? Geo partitioning, cell subdivision and queue isolation.
- How handle location event duplicates/out-of-order? Sequence/timestamp per driver and idempotent update.

## Exercise and answer
Two riders accept same driver simultaneously. **Answer:** conditional update driver status from AVAILABLE to ASSIGNED with version check; only one succeeds. Persist trip-driver association transactionally and make retries idempotent.

## Further reading
- [PostGIS documentation](https://postgis.net/documentation/)
- [Google S2 geometry](https://s2geometry.io/)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
