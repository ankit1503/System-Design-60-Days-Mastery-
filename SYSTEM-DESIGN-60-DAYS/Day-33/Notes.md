# Day 33 — Redundancy, Failover and Multi-Region Architecture

**Learning outcome:** Explain the architecture pattern, its guarantees, trade-offs, operational risks and interview use cases.

## 1. Redundancy and failure domains

Redundancy means multiple components can provide a function. Place replicas across independent failure domains (process, host, rack, zone, region) so one failure does not remove all copies. Shared DNS, identity, network, control plane or software defects can still create common-mode failures.

## 2. Active-passive vs active-active

- Active-passive: one region serves; standby receives replication and takes over after failure. Simpler writes, but failover and data loss windows matter.
- Active-active: multiple regions serve simultaneously. Better locality and potentially availability, but conflict resolution, global uniqueness, routing and consistency are harder.

## 3. Failover and failback

Failover needs detection, decision, routing, promotion, write fencing and client recovery. Failback is not simply turning the old region on; reconcile data, ensure it is safe to rejoin and move traffic gradually.

## 4. Multi-region trade-offs

Global synchronous writes can add WAN latency. Async replication improves write latency but risks data loss or stale reads. Partition data by geography where business rules permit; keep critical invariants coordinated.

## 5. Interview questions

1. Why not active-active everything? Conflict and coordination costs may outweigh benefits.
2. What is a failure domain? A set of resources that can fail from one common cause.
3. What is split brain? Two regions accept conflicting writes as primary.
4. How prevent stale primary writes? Fencing epochs/leases and authoritative promotion.
5. What is failback? Safely returning service/data to preferred region after recovery.

## 6. Exercise and answer

A two-region service loses network connectivity between regions. **Answer:** define which region retains write authority or partition ownership. Do not let both independently commit conflicting global state. Use quorum/lease fencing, explicit degraded mode and reconciliation.

## Further reading
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Google Cloud multi-region architecture](https://cloud.google.com/architecture)
