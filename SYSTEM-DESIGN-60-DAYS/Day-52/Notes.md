# Day 52 — Classic Design: Notification System

**Learning outcome:** Design a production-style system from requirements, APIs, data model, architecture, scale estimates, correctness, reliability and operational trade-offs.

## Requirements
Send email, SMS, push and in-app notifications. Support preferences, templates, priority, scheduling, retries, dedupe, delivery receipts, rate limits, localization and quiet hours.

## Architecture
```mermaid
flowchart LR
 S[Product services] --> API[Notification API]
 API --> P[(Preferences / templates)]
 API --> Q[(Durable queue)]
 Q --> W[Workers]
 W --> E[Email provider]
 W --> SMS[SMS provider]
 W --> PUSH[Push provider]
 W --> DB[(Delivery state)]
```

The API validates intent and records notification request. Workers select channel/provider, apply preferences and quotas, send and persist outcome. Provider callbacks update delivery state.

## Data model
Notification ID, recipient, template/version, channel, priority, scheduled time, idempotency key, status, attempts and provider message ID. Keep sensitive content minimal and define retention.

## Reliability
At-least-once processing may duplicate provider calls. Use idempotency where provider supports it, dedupe notification intents and track attempts. Use exponential backoff for transient failures, DLQ for permanent/poison errors and provider circuit breakers. Separate transactional notification intent from business transaction using outbox.

## Interview follow-ups
- How avoid duplicate sends? Stable notification ID, dedupe record and provider idempotency where available.
- How handle provider outage? Queue, bounded retries, circuit breaker, alternate provider only when safe.
- How respect preferences? Evaluate consent/opt-out and channel rules before dispatch.
- How schedule millions? Partition by due time, delayed queues/time buckets and worker capacity.
- How measure delivery? Accepted, sent, delivered, bounced and opened are distinct states.

## Exercise and answer
Order is committed but email service is down. **Answer:** persist notification intent via outbox; async worker retries. Checkout should not fail because email is unavailable. Track eventual status and DLQ.

## Further reading
- [Amazon SQS documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
- [Twilio messaging docs](https://www.twilio.com/docs/messaging)
