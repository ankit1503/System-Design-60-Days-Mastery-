# Day 08 — Real-Time Communication: WebSockets, Long Polling and SSE

**Chapter standard:** standalone textbook chapter with first-principles explanation, practical system-design context, worked examples, interview questions, exercises and primary references.

## 1. Why real-time communication is different

Traditional request/response works when a client asks and the server responds. Chat, live dashboards, multiplayer applications and collaborative tools also need the server to deliver updates when the client has not just made a request.

Three common choices are long polling, Server-Sent Events (SSE) and WebSockets. They differ in directionality, connection lifecycle, browser support, infrastructure needs and message semantics.

## 2. Long polling

The client sends an HTTP request. The server holds it until an event is available or a timeout occurs, then responds. The client immediately opens the next request.

Advantages: works with ordinary HTTP infrastructure and is relatively simple. Disadvantages: repeated request overhead, server-held requests and reconnect races.

Use it when update frequency is low and compatibility/simplicity matters more than connection efficiency.

## 3. Server-Sent Events (SSE)

SSE is a server-to-client event stream over HTTP. The client opens an EventSource connection and the server sends text events. It supports event IDs and automatic reconnect behavior in browsers.

Good for notifications, dashboards and progress updates where communication is primarily one-way. The client sends commands using normal HTTP endpoints.

Consider proxy buffering, idle timeouts, connection limits, reconnect behavior, event IDs and replay support.

## 4. WebSockets

WebSockets begin with an HTTP upgrade (in common HTTP/1.1 deployments) and then provide a persistent full-duplex channel. Both client and server can send messages over the connection.

Good for chat, presence, collaborative editing, multiplayer and interactive control. The application still needs to define message schema, authentication, authorization, ordering, acknowledgements, replay, heartbeat and backpressure.

## 5. Comparison

| Feature | Long polling | SSE | WebSocket |
|---|---|---|---|
| Direction | Client request, server response | Server → client | Full duplex |
| Connection | Repeated held HTTP requests | Long-lived HTTP stream | Persistent upgraded connection |
| Browser API | Fetch/XHR | EventSource | WebSocket |
| Best fit | Infrequent updates | One-way event stream | Interactive two-way messaging |
| Main concerns | Request churn and timeout | Proxy buffering/reconnect | Connection state, fanout and backpressure |

## 6. Architecture for real-time delivery

```mermaid
flowchart LR
 C[Mobile / Browser] --> GW[Realtime gateway]
 GW --> REG[(Connection registry)]
 GW <--> BUS[(Pub/Sub or event stream)]
 BUS --> W[Message workers]
 W --> DB[(Message store)]
 W --> PUSH[Push provider for offline users]
```

A gateway owns live connections, but it should not necessarily own durable message history. Store messages durably, publish events, and route to the gateway holding the recipient connection. If the recipient is offline, queue/persist and deliver on reconnect.

## 7. Reconnect, ordering and delivery

Networks change. Mobile devices sleep, switch Wi-Fi/cellular and lose connections. A robust client should:
- reconnect with exponential backoff and jitter;
- send last-seen event/message ID;
- deduplicate repeated messages;
- recover missed events from durable storage;
- acknowledge receipt where the product needs delivery status.

Do not promise exactly-once delivery from a socket. A connection can break after server send but before the client processes the message. Use message IDs, acknowledgements and idempotent processing.

## 8. Capacity considerations

Long-lived connections consume file descriptors, memory and connection state. If there are 1 million online clients and each connection consumes 20 KB of effective memory, connection state alone is approximately 20 GB across the fleet, before application buffers and runtime overhead. Measure actual memory per connection and distribute connections across gateways.

Fanout can dominate: one message to a group of 100,000 recipients creates much more work than one point-to-point message. Apply backpressure and define behavior for slow consumers.

## 9. Interview questions

1. When choose SSE? Primarily one-way server-to-client updates.
2. When choose WebSockets? Full-duplex low-latency interaction.
3. Does WebSocket guarantee durable delivery? No; persist messages and implement acknowledgements/replay.
4. Why heartbeats? Detect stale connections and keep intermediary idle timeouts from silently expiring connections.
5. How handle reconnect? Backoff/jitter, resume token/last event ID, dedupe and replay.
6. What is backpressure? A slow consumer cannot process data as fast as it arrives; bound buffers and slow/drop/disconnect according to policy.
7. How scale one million connections? Multiple gateways, connection-aware routing, shared registry/pub-sub and durable message storage.

## 10. Assignment and solution

**Scenario:** build live order tracking. The server sends status updates; the client rarely sends commands.

**Solution:** SSE is a good starting choice. Use authenticated SSE connection, event IDs, durable order-status history and normal HTTP commands. If the product later needs bidirectional low-latency interaction, consider WebSockets. Ensure reconnect can replay events after last ID.

## Further reading
- [RFC 6455 — WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455)
- [WHATWG Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [MDN WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [Google Cloud Load Balancing — WebSocket support](https://docs.cloud.google.com/load-balancing/docs/https)

## Self-check
- [ ] I can choose between long polling, SSE and WebSockets.
- [ ] I can design reconnect and replay.
- [ ] I understand connection memory and fanout.
- [ ] I can explain why sockets do not provide exactly-once business delivery.


---

## Advanced chapter: operating real-time connections

### 1. Choose the transport from the interaction pattern

~~~mermaid
flowchart TD
  A["Need server-to-client updates?"] --> B{"Must client send anytime?"}
  B -->|Yes| C["WebSocket"]
  B -->|No| D{"Updates are one-way and event-like?"}
  D -->|Yes| E["SSE"]
  D -->|No| F["Long polling or ordinary polling"]
~~~

| Mechanism | Direction | Connection behavior | Strong fit |
|---|---|---|---|
| Polling | Client asks repeatedly | Repeated short requests | Infrequent updates |
| Long polling | Client asks; server waits | Request held until event/timeout | Simple near-real-time updates |
| SSE | Server to client | Persistent HTTP response stream | Notifications, dashboards |
| WebSocket | Full duplex | Persistent upgraded connection | Chat, collaboration, interactive apps |

WebSocket is not automatically the best choice for every live feature. If the server only needs to publish updates, SSE can be simpler and works naturally with HTTP semantics.

### 2. WebSocket lifecycle

~~~mermaid
sequenceDiagram
  participant C as Browser / app
  participant E as Edge proxy
  participant S as WebSocket service
  C->>E: HTTP upgrade request
  E->>S: Forward upgrade
  S-->>C: 101 Switching Protocols
  Note over C,S: Persistent bidirectional channel
  C->>S: Client message
  S-->>C: Server event
  S-->>C: Ping / heartbeat
  C-->>S: Pong
  C->>S: Close frame
  S-->>C: Close frame
~~~

The initial handshake is HTTP-based. After upgrade, frames travel over the connection. A reverse proxy must support WebSocket upgrades and suitable idle timeouts. Authentication can occur during the handshake or through a carefully designed application message, but do not accept unauthenticated subscriptions.

### 3. SSE framing and reconnect behavior

SSE uses a text stream with event fields such as event, id, retry, and data. The browser EventSource API can reconnect automatically. The server can send an event ID; the client reconnects with Last-Event-ID so the server can resume from a known position if it retains events.

SSE is one-way from server to client. Client actions use normal HTTP requests. This separation can simplify authorization, caching, and observability.

### 4. Heartbeats, presence and dead connections

A TCP connection can remain apparently established after a mobile device loses connectivity. Use application-level heartbeats or transport keepalives, idle timeouts, and cleanup logic. A heartbeat proves recent liveness, not that a user is actively looking at the screen.

Presence should be modeled with leases/expiry rather than a permanent online boolean. A device can disappear without sending a clean disconnect.

### 5. Scaling persistent connections

~~~mermaid
flowchart LR
  C1["Clients"] --> LB["Connection-aware load balancer"]
  LB --> G1["Gateway A"]
  LB --> G2["Gateway B"]
  G1 --> R["Presence / connection registry"]
  G2 --> R
  P["Message producer"] --> B["Broker / pub-sub"]
  B --> G1
  B --> G2
~~~

A gateway owns the live sockets connected to it. A message for a user connected to another gateway must be routed through a broker or distributed connection registry. Sticky sessions can help keep reconnects on the same node, but they do not solve cross-node message delivery or node failure.

Capacity planning must consider concurrent connections, memory per connection, outbound queue size, heartbeat rate, file descriptors, TLS cost, and reconnect storms.

### 6. Backpressure and slow clients

Bound outgoing queues per connection. When a client is slow:
- Pause reading upstream messages where possible.
- Drop replaceable ephemeral updates such as cursor positions.
- Persist durable messages for later delivery.
- Disconnect clients whose queues remain over limit.
- Resume from a sequence/event ID after reconnect.

Never let one slow client create an unbounded memory queue.

### 7. Reliability semantics

A live socket does not guarantee exactly-once delivery. Connections break and clients reconnect. Give durable messages stable IDs, persist them, acknowledge at the application layer, and deduplicate on receipt. Distinguish sent, delivered, and read states; they mean different things.

### 8. Interview questions

**Why is WebSocket not the same as TCP?** TCP is a byte-stream transport. WebSocket defines message framing and control frames over a persistent connection.

**How do you scale chat across many gateway instances?** Keep local socket ownership at gateways, use a broker to route events between gateways, persist durable messages, and maintain expiring presence/connection metadata.

**How do you recover after reconnect?** Client supplies its last acknowledged event/message ID; server replays retained durable messages and deduplicates.

### 9. Solved design exercise

**Requirement:** Live order tracking, where customers only receive status updates.

**Solution:** Prefer SSE if the interaction is one-way. The client opens an authenticated stream for its order. The service emits status changes with monotonically ordered event IDs. On reconnect, Last-Event-ID resumes from a durable event log or the latest order state. Normal HTTP endpoints handle cancellation and other commands. Add per-user authorization, heartbeat, bounded queues, and fallback polling for unsupported networks.
