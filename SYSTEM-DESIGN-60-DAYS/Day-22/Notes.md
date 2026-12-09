# Day 22 — Delivery Guarantees, Idempotency and Deduplication

**Learning outcome:** Explain the distributed-systems guarantee, identify assumptions and failure cases, and defend the design in an interview.

## 1. Delivery vs processing semantics

A broker can deliver a message more than once, fail before acknowledgement, or lose a response after a consumer completed work. Distinguish:
- delivery attempt;
- consumer processing;
- durable business side effect;
- acknowledgement/offset commit.

## 2. At-most-once

A message is delivered zero or one times. If the consumer acknowledges before processing and then crashes, the work may be lost. Useful only when loss is acceptable or data can be reconstructed.

## 3. At-least-once

The broker redelivers until acknowledged or policy expires. Work should not be lost easily, but duplicates are possible. This is a common practical choice.

## 4. Exactly-once: be precise

“Exactly once” can refer to broker processing/offset transactions within a defined boundary. It does not automatically guarantee exactly-once effects across arbitrary external systems such as payment providers, email or another database.

For business operations, aim for **effectively-once effects** using durable idempotency:
- stable event ID or idempotency key;
- unique constraint/deduplication record;
- atomic transaction that records processed ID and applies state change;
- safe retry behavior;
- reconciliation for ambiguous external outcomes.

## 5. Idempotent consumer

Pseudo-flow:
1. Begin DB transaction.
2. Insert event ID into processed_events with unique constraint.
3. If already exists, commit/no-op and acknowledge.
4. Apply business state update.
5. Commit.
6. Acknowledge broker message.

The dedupe marker and business update must commit atomically in the same database transaction.

## 6. External provider example

A payment provider may charge a card and then the network response is lost. The application must retry using the same provider-supported idempotency key or query status. A new key may create a second charge.

## 7. Interview questions

1. At-most vs at-least once? Possible loss vs possible duplicates.
2. Does Kafka exactly-once mean exactly-once payment? No; external side effects need idempotency/reconciliation.
3. Where store dedupe IDs? Durable store with uniqueness and retention covering replay horizon.
4. Why not dedupe only in memory? Process restart loses memory and duplicates return.
5. What if the same event ID has different payload? Treat as producer/data-integrity error; alert and quarantine.

## 8. Exercise and answer

A consumer sends invoice email, then crashes before acknowledgement. **Answer:** redelivery may send a duplicate email. Use provider idempotency if available, persist notification intent and delivery state, or accept at-least-once email with a dedupe key and reconciliation. Do not claim exactly-once email without provider guarantees.

## Further reading
- [Kafka delivery semantics](https://kafka.apache.org/documentation/#semantics)
- [SQS message visibility and delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [AWS Builders' Library: Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
