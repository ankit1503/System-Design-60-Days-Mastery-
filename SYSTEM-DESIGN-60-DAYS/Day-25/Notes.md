# Day 25 — Leader Election, Distributed Locks and Quorums

**Learning outcome:** Explain the distributed-systems guarantee, identify assumptions and failure cases, and defend the design in an interview.

## 1. Leader election

A leader coordinates a task such as log replication, scheduled work or partition ownership. Election requires membership, timeouts, voting and a way to prevent an old leader from acting after a new one is chosen.

A timeout is suspicion, not proof of failure. A slow network can make a healthy node appear dead. Use terms/epochs and quorum-based election to avoid multiple leaders being accepted.

## 2. Distributed locks

A distributed lock coordinates access to a shared resource. Common mistakes include assuming lock expiry proves the previous owner stopped, using wall-clock time as a correctness guarantee, or allowing stale lock holders to write after lease expiration.

## 3. Fencing tokens

A lock service grants a monotonically increasing fencing token with each ownership grant. The protected resource remembers the highest token it has accepted and rejects writes with an older token. This prevents an old process from writing after a newer owner takes over.

Example:
- Worker A obtains token 41.
- A pauses for a long time; its lease expires.
- Worker B obtains token 42 and writes.
- A resumes and attempts a write with 41.
- Storage rejects token 41 because it has already accepted 42.

The resource must enforce the token; merely generating it in the lock service is not enough.

## 4. Quorums

A quorum is a subset of replicas required to approve an operation. Majority quorums intersect. Read/write quorums can be selected to overlap, but consistency depends on protocol assumptions, versions and concurrent writes.

## 5. Prefer avoiding distributed locks

If possible, use:
- database unique constraints;
- atomic compare-and-set;
- idempotent state transitions;
- partition ownership;
- queue consumer groups;
- single-writer design.

Locks introduce expiry, failure, fencing and operational complexity.

## 6. Interview questions

1. Why is a lease not enough? Old holder may pause and resume after lease expiry.
2. What is a fencing token? Monotonically increasing ownership epoch enforced by the resource.
3. What is split brain? Multiple nodes believe they own leadership and act concurrently.
4. Why majority quorum? Quorums intersect and support safe coordination.
5. When avoid distributed locks? When database constraints, atomic operations or single-writer partitioning solve the problem more simply.

## 7. Exercise and answer

A cron job must run once across 10 workers. **Answer:** use a coordination service or database lease with monotonically increasing fencing token; make the job's side effects idempotent and have storage reject stale tokens. “Exactly once” execution cannot be guaranteed by a lease alone.

## Further reading
- [etcd concurrency API](https://etcd.io/docs/v3.5/dev-guide/api_concurrency_reference_v3/)
- [ZooKeeper recipes](https://zookeeper.apache.org/doc/current/recipes.html)
- [Google SRE: Managing Critical State](https://sre.google/sre-book/managing-critical-state/)
