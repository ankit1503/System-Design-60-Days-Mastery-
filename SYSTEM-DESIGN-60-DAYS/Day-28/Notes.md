# Day 28 — CAP, PACELC and Consistency Models

**Learning outcome:** Explain the architecture pattern, its guarantees, trade-offs, operational risks and interview use cases.

## 1. Why consistency matters

Replicas can disagree temporarily or permanently. A consistency model defines what values a read is allowed to return relative to completed writes and concurrent operations. Choose guarantees from product invariants, not database marketing labels.

## 2. Strong consistency / linearizability

Linearizability makes each operation appear to take effect atomically at one point between invocation and response, respecting real-time order. If write W completes before read R begins, R must observe W or a later write. It is useful for inventory reservations, account balances and unique ownership, but can cost latency/availability across regions.

“Strong consistency” is used loosely; specify the exact guarantee (linearizability, serializability, read-your-writes, etc.).

## 3. Eventual and causal consistency

- **Eventual consistency:** if updates stop and replicas can communicate, replicas eventually converge. A read may temporarily return stale data.
- **Causal consistency:** causally related operations are observed in causal order; concurrent operations may be seen in different orders.
- **Read-your-writes:** a client sees its own completed writes.
- **Monotonic reads:** once a client sees a value, later reads do not move backward.
- **Sequential consistency:** operations appear in one total order consistent with each process's program order, but not necessarily real-time order.

## 4. CAP theorem

During a network partition, a distributed data system cannot guarantee both:
- **Consistency** in the linearizable sense;
- **Availability** in the CAP sense (every request to a non-failing node receives a non-error response).

Partition tolerance is not an optional feature in a real distributed system; networks can partition. The practical choice during partition is whether to reject/timeout some operations to preserve consistency or accept operations that may temporarily diverge.

CAP is about partition scenarios, not a statement that normal operation must choose only two properties.

## 5. PACELC

PACELC extends the discussion:
- If Partition (P), choose between Availability (A) and Consistency (C).
- Else (E), even without a partition, choose between Latency (L) and Consistency (C).

A system may pay cross-region coordination latency to preserve strong consistency during normal operation.

## 6. Choose per operation

| Operation | Possible requirement |
|---|---|
| Bank transfer ledger | Strong transactional correctness |
| Product description | Eventual freshness may be acceptable |
| Like count | Approximate/eventual may be acceptable |
| Cart | Read-your-writes and conflict-aware updates |
| Inventory reservation | Atomic conditional update / strong invariant |

## 7. Interview questions

1. Does CAP mean “pick any two”? No; the trade-off is specifically during partitions, and definitions matter.
2. What does PACELC add? Normal-operation latency/consistency trade-off.
3. Is eventual consistency data loss? Not inherently; it describes convergence, not durability.
4. Can a system offer different consistency per operation? Yes; choose based on invariants and API contract.
5. Why is linearizability expensive across regions? Coordination and network round trips can add latency and reduce availability during partition.

## 8. Exercise and answer

Design likes and bank balances. **Answer:** like count can often tolerate eventual consistency or approximate aggregation; bank balance/ledger needs atomic, strongly coordinated correctness. Do not choose one global consistency level for all data.

## Further reading
- [Gilbert and Lynch CAP proof](https://doi.org/10.1145/564585.564601)
- [PACELC paper — Daniel Abadi](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf)
- [Jepsen consistency models](https://jepsen.io/consistency)
- [Amazon S3 strong consistency announcement](https://aws.amazon.com/s3/consistency/)
