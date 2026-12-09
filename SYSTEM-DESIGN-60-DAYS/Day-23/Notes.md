# Day 23 — Dead-Letter Queues, Backpressure, Batch and Stream Processing

**Learning outcome:** Explain the distributed-systems guarantee, identify assumptions and failure cases, and defend the design in an interview.

## 1. Poison messages and dead-letter queues

A poison message repeatedly fails due to invalid data, incompatible schema or a deterministic consumer bug. Retrying forever blocks progress and wastes capacity. After a bounded number of attempts, route it to a dead-letter queue (DLQ) with original payload, error reason, attempt count and correlation metadata.

A DLQ is not a trash can. It needs ownership, alerting, inspection, redrive tooling, retention and a safe replay process. Fix the cause before redriving; replay can repeat side effects.

## 2. Retry strategy

Use bounded retries, exponential backoff and jitter. Classify errors:
- transient: timeout, temporary unavailable, throttling;
- permanent: invalid schema, unauthorized, unsupported operation;
- ambiguous: external side effect may have succeeded.

Do not retry permanent errors endlessly. For ambiguous effects, use idempotency and status reconciliation.

## 3. Backpressure

Backpressure prevents a fast producer from overwhelming a slow consumer. Techniques:
- bounded queues;
- producer throttling;
- demand signaling;
- concurrency limits;
- load shedding;
- pause/resume consumption;
- rate-limited retries.

Unbounded queues turn overload into memory exhaustion and long delays. Monitor queue depth and oldest-message age, not only consumer CPU.

## 4. Batch vs stream processing

Batch processing groups finite data and runs periodically; efficient for large scans, reports and offline ETL. Stream processing handles continuous events with low latency; it must address windows, late/out-of-order events, state, checkpointing and replay.

Micro-batching trades a small delay for throughput efficiency. Event time is when event occurred; processing time is when system handles it. Watermarks estimate how far event-time processing can progress despite late events.

## 5. Queue capacity example

Producer sends 1,200 messages/s; consumers process 1,000/s. Backlog grows by 200/s. During a 60-second overload, backlog increases by 12,000 messages. If each message plus metadata averages 2 KB, that is roughly 24 MB of payload/metadata before broker overhead and replication.

## 6. Interview questions

1. Why use DLQ? Isolate poison messages and preserve visibility for investigation.
2. How redrive safely? Fix cause, replay in controlled batches, preserve IDs and idempotency.
3. What is backpressure? Producer/consumer coordination that limits work to sustainable capacity.
4. Why monitor oldest-message age? Queue depth alone does not reveal whether important work is becoming stale.
5. Batch vs stream? Finite high-throughput processing vs continuous low-latency event handling.

## 7. Exercise and answer

A consumer is offline for 30 minutes while 500 messages/s arrive. **Answer:** backlog = 500 × 1,800 = 900,000 messages. Estimate storage with message size and replication; ensure retention and quotas cover it. On recovery, consumer throughput must exceed incoming rate to drain backlog. If it processes 700/s while 500/s continue, net drain is 200/s and recovery takes 4,500 seconds (75 minutes), assuming constant rates.

## Further reading
- [Kafka consumer documentation](https://kafka.apache.org/documentation/#consumerconfigs)
- [RabbitMQ consumer acknowledgements](https://www.rabbitmq.com/docs/confirms)
- [AWS SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
