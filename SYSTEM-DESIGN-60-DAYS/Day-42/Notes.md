# Day 42 — Unique ID Generation: UUID, Snowflake and Sequences

**Learning outcome:** Understand the specialized technique, its accuracy/consistency/cost trade-offs and where it belongs in a production design.

## Requirements first
An ID scheme may need uniqueness, global generation without a central DB, approximate time ordering, compactness, index locality, privacy and ability to generate while disconnected. These goals conflict.

## Database sequences
A centralized sequence is simple and unique within its authority, but can become a coordination dependency and may create gaps. Gaps are usually acceptable; IDs should not be treated as counts.

## UUID
UUIDs are 128-bit identifiers. Random UUIDs provide decentralized generation with extremely low collision probability but are not naturally time ordered in the same way as time-based IDs. Time-ordered UUID variants improve index locality but may reveal temporal information.

## Snowflake-style IDs
A Snowflake-style ID typically combines timestamp, worker/machine identifier and per-time-unit sequence. It is compact and roughly time-sortable. Requirements:
- unique worker ID allocation;
- clock rollback handling;
- sequence overflow behavior;
- timestamp epoch/bit allocation;
- cross-region uniqueness;
- privacy implications.

If the clock moves backward, a generator may wait, use logical time or fail safely. Never silently emit duplicate IDs.

## Interview questions
1. Why not use auto-increment globally? Central coordination and cross-region scaling constraints.
2. UUID vs Snowflake? Random decentralized uniqueness vs compact time-sortable distributed ID with clock/worker coordination.
3. Does a Snowflake ID prove exact event order? No; clock skew and same-time sequences complicate ordering.
4. Can IDs leak information? Time-ordered IDs may reveal creation time or volume.

## Exercise and answer
Generate IDs across 20 nodes in two regions. **Answer:** allocate unique worker IDs or use UUIDs; if using Snowflake, coordinate worker-ID assignment and design clock rollback/region bits. Document collision and ordering guarantees.

## Further reading
- [RFC 9562 — UUID](https://www.rfc-editor.org/rfc/rfc9562)
- [Twitter Snowflake background](https://blog.x.com/engineering/en_us/a/2010/announcing-snowflake)
- [Sonyflake implementation](https://github.com/sony/sonyflake)
