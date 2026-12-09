# Day 21 — Messaging: Queues, Pub/Sub and Event Streaming

**Learning outcome:** Explain the distributed-systems guarantee, identify assumptions and failure cases, and defend the design in an interview.

## 1. Why asynchronous messaging?

A synchronous request waits for the downstream operation to finish. This is simple but couples availability and latency: if email provider is slow, should order creation also be slow? Messaging lets the producer persist work and continue while consumers process independently.

## 2. Queue vs pub/sub vs event log

- **Work queue:** a message is typically processed by one competing consumer from a group. Useful for jobs such as image resizing.
- **Pub/sub:** an event is delivered to multiple subscribers. Useful when order-created triggers email, analytics and inventory workflows.
- **Event stream/log:** durable ordered records within partitions, retained for a configured period and replayable by consumers. Useful for event pipelines and multiple independent consumer groups.

The words vary by product. Understand broker semantics rather than assuming all products implement the same model.

## 3. Kafka, RabbitMQ and SQS concepts

- **Kafka:** topics are split into partitions; records within a partition are ordered. Consumer groups divide partitions among consumers. Offsets track progress. Retention enables replay.
- **RabbitMQ:** exchanges route messages to queues using routing keys/bindings; acknowledgements and queue semantics support work distribution and routing patterns.
- **Amazon SQS:** managed queue service; standard queues provide at-least-once delivery and best-effort ordering, while FIFO queues provide ordering/deduplication features within documented limits.

Choose based on replay, ordering, routing, retention, operations, throughput and managed-service needs.

## 4. Message contract

A robust event includes event ID, type, schema version, occurred-at timestamp, producer, aggregate/entity ID and payload. Do not put secrets or unnecessary personal data in events. Design schema evolution and retention/deletion rules.

## 5. Partitioning and ordering

Ordering is generally scoped, not global. Kafka preserves order within a partition. Use a key such as order ID when events for one order must be ordered together. A hot key can overload one partition. Global ordering is expensive and rarely necessary.

## 6. Architecture

```mermaid
flowchart LR
 O[Order service] -->|OrderCreated| B[(Broker)]
 B --> E[Email consumer]
 B --> A[Analytics consumer]
 B --> I[Inventory consumer]
 E --> P[Email provider]
 I --> DB[(Inventory DB)]
```

## 7. Interview questions

1. Queue vs pub/sub? Queue distributes work among consumers; pub/sub broadcasts to independent subscribers.
2. Why Kafka? Durable partitioned log, replay and high-throughput stream processing.
3. Why RabbitMQ? Flexible routing and queue semantics for task distribution.
4. Why SQS? Managed queue with reduced broker operations.
5. Is ordering global? Usually no; often partition- or queue-scoped.
6. What if a consumer crashes? Unacknowledged work can be redelivered according to broker semantics; consumer must be idempotent.

## 8. Exercise and answer

An order should trigger email, analytics and invoice generation. **Answer:** publish an OrderCreated event to a durable broker; each consumer group independently processes it. Persist the event with a transactional outbox to avoid DB commit + publish dual-write loss.

## Further reading
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [RabbitMQ documentation](https://www.rabbitmq.com/docs)
- [Amazon SQS developer guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
