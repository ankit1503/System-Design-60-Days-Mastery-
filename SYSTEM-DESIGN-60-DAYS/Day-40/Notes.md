# Day 40 — Probabilistic Data Structures: Bloom Filter, HyperLogLog and Count-Min Sketch

**Learning outcome:** Understand the specialized technique, its accuracy/consistency/cost trade-offs and where it belongs in a production design.

## Why probabilistic structures?
Large systems often need approximate answers using much less memory than exact sets or counters. These structures trade a controlled error probability for bounded space and fast operations. They are not interchangeable: each estimates a different thing.

## Bloom filter
A Bloom filter represents set membership with a bit array and multiple hash functions. Insert sets k bits; lookup checks them. If any bit is zero, the item is definitely absent. If all are one, it is probably present. Standard Bloom filters have false positives but no false negatives, assuming no deletion and correct operation.

Use it to avoid expensive database lookups for likely-missing keys. A false positive still causes a real lookup; it must never be used as proof of authorization or ownership.

## HyperLogLog
HyperLogLog estimates the number of distinct elements (cardinality) using compact registers and hash patterns. It is useful for approximate unique visitor counts, distinct IDs and large-scale analytics. It estimates count, not the actual set.

## Count-Min Sketch
Count-Min Sketch estimates item frequency in a stream using several hashed counter arrays. It can overestimate due to collisions but does not underestimate under the basic insertion-only model. Useful for heavy hitters and approximate request counts.

## Choosing
- Membership: Bloom filter.
- Approximate unique count: HyperLogLog.
- Approximate frequency: Count-Min Sketch.

## Interview follow-ups
1. Can Bloom filter say “absent” incorrectly? Not in the standard model; it may say “present” for an absent item.
2. Why use HLL? Count unique values with small memory.
3. Why does Count-Min overestimate? Hash collisions add unrelated counts.
4. Can these enforce financial correctness? No; approximate structures are for probabilistic analytics/optimization, not authoritative invariants.

## Exercise
A crawler wants to avoid fetching URLs already seen. **Answer:** use a Bloom filter as a fast pre-check, but if false positives are unacceptable, confirm with a durable exact store. Tune bit count and hash count for target false-positive rate.

## Further reading
- [Bloom filter overview](https://en.wikipedia.org/wiki/Bloom_filter)
- [HyperLogLog paper](https://algo.inria.fr/flajolet/Publications/FlFuGaMe07.pdf)
- [Count-Min Sketch paper](https://dimacs.rutgers.edu/~graham/pubs/papers/cm-full.pdf)
