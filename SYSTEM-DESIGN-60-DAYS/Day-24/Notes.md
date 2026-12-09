# Day 24 — Consensus Algorithms: Paxos, Raft and Replicated Logs

**Learning outcome:** Explain the distributed-systems guarantee, identify assumptions and failure cases, and defend the design in an interview.

## 1. What is consensus?

Consensus lets distributed nodes agree on a value or ordered sequence despite some failures, under stated timing and fault assumptions. It is used for replicated logs, metadata, configuration, leader election and coordination.

Two properties:
- **Safety:** nothing bad happens; nodes do not commit conflicting values for the same log position.
- **Liveness:** something good eventually happens; the system makes progress when assumptions allow it.

A network partition or slow node makes progress difficult. Consensus protocols use quorums and timeouts but cannot make an asynchronous network perfectly predictable.

## 2. Quorums and majority

For N=5 nodes, a majority is 3. If two majorities are chosen from the same 5-node set, they intersect in at least one node. This intersection helps preserve safety when protocol rules prevent a node from voting inconsistently.

A majority can tolerate up to floor((N-1)/2) crash failures for a 2f+1 cluster, assuming network and storage behavior satisfy the protocol.

## 3. Raft overview

Raft divides consensus into leader election, log replication and safety:
1. Nodes begin as followers.
2. If a follower does not hear from a leader, it starts an election and increments its term.
3. Candidate requests votes.
4. A majority elects a leader.
5. Leader appends client commands to its log and replicates entries.
6. Once committed according to Raft rules, entries are applied to the state machine.

```mermaid
sequenceDiagram
 participant F1 as Follower A
 participant C as Candidate
 participant F2 as Follower B
 participant F3 as Follower C
 C->>F1: RequestVote(term)
 F1-->>C: VoteGranted
 C->>F2: RequestVote(term)
 F2-->>C: VoteGranted
 Note over C,F2: Majority reached
 C->>F3: AppendEntries (new leader)
```

The real protocol includes log freshness checks, terms, commit index, snapshots and membership-change rules. Do not implement a production consensus protocol from this simplified sketch.

## 4. Paxos

Paxos is a family of consensus protocols based on proposers, acceptors and learners. A proposer prepares a proposal number, obtains promises from a quorum, then proposes a value consistent with prior accepted proposals. Multi-Paxos optimizes repeated agreement with a stable leader.

Paxos and Raft solve related consensus problems but have different protocol structures. Raft emphasizes understandability; Paxos has a long history and multiple variants.

## 5. Why consensus is hard

The FLP result shows deterministic consensus cannot guarantee termination in a fully asynchronous system with even one crash failure. Practical systems assume partial synchrony or use randomized/time-based mechanisms to make progress when the network behaves sufficiently well.

## 6. Interview questions

1. What is consensus? Agreement on a value/log among distributed nodes under failure assumptions.
2. Why majority? Quorum intersection helps prevent conflicting decisions.
3. What does Raft leader do? Orders writes and replicates log entries.
4. Does leader election alone guarantee consistency? No; log matching, terms, commit rules and membership safety matter.
5. What is safety vs liveness? Correctness vs progress.
6. Can consensus always make progress during partition? No; a side without quorum cannot safely commit.

## 7. Exercise and answer

A 5-node Raft cluster loses two nodes. Can it accept writes? **Answer:** the remaining 3 nodes form a majority and can make progress if they can communicate and contain a valid leader. If only 2 remain, no majority; safe writes stop until quorum returns.

## Further reading
- [Raft paper](https://raft.github.io/raft.pdf)
- [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
- [Google SRE: Managing Critical State](https://sre.google/sre-book/managing-critical-state/)
