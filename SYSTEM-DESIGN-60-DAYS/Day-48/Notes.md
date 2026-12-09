# Day 48 — Classic Design: Chat Application / WhatsApp

**Learning outcome:** Translate product requirements into APIs, data models, architecture, capacity estimates, failure handling and trade-offs.

## 1. Requirements

One-to-one and group conversations, durable history, low-latency delivery, offline delivery, multiple devices, delivery/read receipts, presence, media and end-to-end encryption requirements if in scope.

## 2. Core entities

Conversation, participant, message, per-conversation sequence, device session, delivery receipt and attachment metadata. Message ID and idempotency key prevent duplicates.

## 3. Architecture

```mermaid
flowchart LR
 C[Clients] <--> GW[WebSocket gateways]
 GW <--> REG[(Connection registry)]
 GW --> MSG[Message service]
 MSG --> DB[(Message store)]
 MSG --> BUS[(Event bus)]
 BUS --> D[Delivery workers]
 D --> GW
 D --> PUSH[Push provider]
```

Gateway manages live connections; message service persists messages; event bus distributes delivery; push provider wakes offline devices. Do not use gateway memory as durable history.

## 4. Ordering and delivery

Define ordering per conversation, not globally. Assign sequence numbers transactionally or through a partitioned sequencer. At-least-once delivery plus message IDs and client deduplication is often practical. On reconnect, client sends last acknowledged sequence and fetches missing messages.

## 5. Group chat and presence

Group fanout can be push to online members and durable inbox/offline queue for others. Large groups require batching and rate limits. Presence is ephemeral and can use TTL/heartbeat; it should not be treated as perfectly accurate.

## 6. Interview follow-ups

- How guarantee ordering? Per-conversation sequence/partition.
- What if gateway crashes? Reconnect to another gateway and sync from durable store.
- How know delivered? Device acknowledgements; distinguish server accepted, delivered and read.
- How handle duplicate sends? Client-generated idempotency ID.
- How scale groups? Fanout workers, batching and partitioning.

## Exercise and answer

A message send times out after server persistence. **Answer:** retry with same client message ID; server unique constraint returns existing message. Client reconciles by message ID and sequence.

## Further reading
- [RFC 6455 — WebSocket](https://www.rfc-editor.org/rfc/rfc6455)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
