# Day 26 — Clocks, Ordering, Gossip, Heartbeats and Split Brain

**Learning outcome:** Explain the distributed-systems guarantee, identify assumptions and failure cases, and defend the design in an interview.

## 1. Physical clocks are imperfect

Machines have wall clocks that can differ due to drift, synchronization error and adjustments. A timestamp from machine A cannot always prove an event happened before a timestamp from machine B. Use monotonic clocks for measuring elapsed durations and logical clocks for causal ordering.

## 2. Lamport clocks

Each process maintains a counter:
- increment before each local event;
- attach counter to sent messages;
- on receive, set counter to max(local, received)+1.

If event A happened-before B, Lamport clock(A) < clock(B). The reverse is not necessarily true: a smaller timestamp does not prove causality.

## 3. Vector clocks

Vector clocks track a counter per participant. They can identify causally related vs concurrent updates. If neither vector is component-wise less than the other, events are concurrent. This is useful for conflict detection but vectors grow with participant count and membership changes are difficult.

## 4. Gossip and heartbeats

Heartbeats periodically indicate a node is responsive. Missing heartbeat does not prove failure; the network or node may be delayed. Gossip spreads membership and health information peer-to-peer, scaling better than every node polling a central coordinator. SWIM-like protocols separate failure detection from membership dissemination.

## 5. Ordering

Distinguish:
- total order: all participants observe one common order;
- per-key/partition order: events for one entity are ordered;
- causal order: cause precedes effect;
- arrival order: order observed by one receiver.

Global total order is expensive. Most systems need only per-account, per-order or per-conversation ordering.

## 6. Split brain

A partition can cause two sides to believe they are primary. Prevent conflicting writes with quorum-based leadership, epochs/terms, fencing tokens and explicit failover policy. A timeout alone cannot safely establish exclusive ownership.

## 7. Interview questions

1. Why can't wall clock order distributed events? Clock skew and drift.
2. What does Lamport clock guarantee? If A happens-before B, L(A)<L(B); not converse.
3. What do vector clocks add? Detect concurrency/causal relationships.
4. What is gossip? Peer-to-peer dissemination of membership/state.
5. Does missed heartbeat mean dead? No, only suspected unreachable.
6. How prevent split brain? Quorum, term/epoch and fencing enforced by resource.

## 8. Exercise and answer

Two offline replicas edit the same profile field. Their vector clocks are incomparable. **Answer:** updates are concurrent; apply a domain conflict policy, preserve both versions for resolution or use a mergeable data type. Do not blindly assume latest wall-clock timestamp is correct.

## Further reading
- [Lamport: Time, Clocks and the Ordering of Events](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)
- [SWIM membership protocol paper](https://www.cs.cornell.edu/projects/ladis2009/papers/LADIS2009-final.pdf)
- [Jepsen consistency models](https://jepsen.io/consistency)
