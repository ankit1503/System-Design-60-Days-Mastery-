# Day 15 — Replication: Leader-Follower, Multi-Leader and Leaderless

**Learning outcome:** Understand the storage model, reason from access patterns, calculate the relevant trade-offs and explain the design in an interview.

## 1. Why replicate data?

Replication keeps copies of data on multiple nodes. It can improve read capacity, availability and geographic locality. It also creates consistency problems: copies can lag, conflict or become unavailable.

## 2. Leader-follower replication

A leader accepts writes and propagates a log/change stream to followers. Reads may go to leader or followers.

- Synchronous replication waits for selected followers before acknowledging; lower risk of losing acknowledged writes but higher latency and lower availability during replica/network problems.
- Asynchronous replication acknowledges before followers catch up; lower write latency but acknowledged writes may be lost if the leader fails before replication.

Read replicas can return stale data. For read-your-writes, route a client to the leader for a period or wait until replica position reaches the write's log position.

## 3. Multi-leader replication

Multiple leaders accept writes, often in different regions. This can improve local write availability but creates conflicts when two leaders update the same logical record. Conflict resolution may use application rules, versions, CRDTs or manual resolution. Last-write-wins can discard meaningful updates.

## 4. Leaderless replication and quorums

Leaderless systems replicate writes to N replicas. A write may be acknowledged after W replicas; a read may query R replicas. If `R + W > N`, read and write quorums overlap under ideal assumptions, but this alone does not guarantee linearizability. Concurrent writes, sloppy quorums and repair behavior matter.

Example N=3, W=2, R=2: a read quorum intersects a completed write quorum in at least one replica. The client still needs version reconciliation and the system's documented consistency semantics.

## 5. Repair mechanisms

- Read repair: update stale replicas during reads.
- Anti-entropy: background comparison/repair of replica state.
- Hinted handoff: temporarily store a write for an unavailable replica and deliver later.
- Conflict resolution: determine a winning or merged value.

## 6. Failure scenarios

Leader crash, network partition, replication lag, stale reads, split brain, conflicting updates and recovery from old replica snapshots. Failover must fence the old leader so it cannot continue accepting writes after a new leader takes over.

## 7. Interview questions

1. Why use read replicas? Scale reads and improve locality.
2. Why can read replicas be stale? Async replication lag.
3. Sync vs async replication? Sync waits for replication acknowledgement; async does not.
4. What is quorum? A subset of replicas whose acknowledgements determine operation completion.
5. Does R+W>N guarantee strong consistency? No; it ensures overlap under assumptions, but versioning, concurrency and protocol semantics matter.
6. What is split brain? Multiple nodes believe they are authoritative leaders and accept conflicting writes.

## 8. Exercise and answer

A profile update must be visible immediately to the same user but other users can see it shortly later. **Answer:** write to leader and use session/read-your-writes routing for the updating user; other reads can use replicas if bounded staleness is acceptable. Document maximum lag and fallback if replica lag exceeds threshold.

## Further reading
- [Dynamo paper](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html)
- [PostgreSQL streaming replication](https://www.postgresql.org/docs/current/warm-standby.html)
- *Designing Data-Intensive Applications*, replication chapter.
