# Day 08 — How to Send Live Updates: Polling, SSE and WebSockets

> **Today's goal:** Understand how an app can receive new information without asking the server again and again. We will compare polling, long polling, Server-Sent Events and WebSockets using a chat app and a live order tracker.

## 1. The problem: how does the phone know something changed?

Imagine you order food. You want to see:
- Order confirmed.
- Restaurant preparing food.
- Delivery partner assigned.
- Food picked up.
- Food delivered.

You do not want to close and reopen the app every few seconds to check.

The server needs a way to send new information to the app. This is called **real-time communication**. "Real-time" usually means very quickly, not literally zero delay.

## 2. Option 1: Polling — keep asking the server

Polling is the simplest idea.

Every 5 seconds, the app asks:
"Has my order status changed?"

~~~mermaid
sequenceDiagram
  participant App as Mobile app
  participant S as Server
  loop Every 5 seconds
    App->>S: Any new order status?
    S-->>App: No change / New status
  end
~~~

**Good points:**
- Very simple.
- Works with ordinary HTTP requests.
- Easy to understand and debug.

**Problems:**
- Many requests may be made even when nothing changes.
- Updates may be delayed until the next poll.
- Large numbers of users create unnecessary traffic.

Example: 100,000 users poll every 5 seconds.

Requests per second = 100,000 ÷ 5 = 20,000 requests/second.

Most of those requests may simply ask "Anything new?" and receive "No."

## 3. Option 2: Long polling — ask and wait

Instead of asking every 5 seconds, the app asks once and the server waits until:
- New information is available, or
- A timeout is reached.

Then the server replies. The app immediately makes another request.

~~~mermaid
sequenceDiagram
  participant App as App
  participant S as Server
  App->>S: Wait for an update
  Note over S: Hold request open
  S-->>App: New order status
  App->>S: Wait for next update
  Note over S: Hold request open
~~~

This reduces empty repeated requests, but the server must manage many requests that stay open while waiting.

## 4. Option 3: Server-Sent Events (SSE) — server sends updates

SSE lets the app open one long HTTP connection. The server can send updates over that connection whenever something changes.

Think of subscribing to a news channel. You connect once and receive new headlines as they arrive.

~~~mermaid
sequenceDiagram
  participant App as Browser / app
  participant S as Server
  App->>S: Open event stream
  S-->>App: Connection stays open
  S-->>App: Order confirmed
  S-->>App: Driver assigned
  S-->>App: Food picked up
~~~

SSE is mainly one-way:
- Server sends updates to the client.
- Client sends actions using normal HTTP requests.

Good for:
- Live order tracking.
- Notifications.
- Dashboard updates.
- Progress of a long-running job.

## 5. Option 4: WebSockets — both sides can send anytime

Imagine a chat application.

You send a message to your friend. Your friend can reply at any moment. The server can also send a new message to you without waiting for you to ask.

WebSockets create a long-lived two-way connection.

~~~mermaid
sequenceDiagram
  participant A as User A
  participant S as Chat server
  participant B as User B
  A->>S: Connect
  B->>S: Connect
  A->>S: Hi!
  S-->>B: New message: Hi!
  B->>S: Hello!
  S-->>A: New message: Hello!
~~~

Good for:
- Chat applications.
- Multiplayer games.
- Collaborative editing.
- Live dashboards where both sides exchange data.

WebSocket starts with an HTTP handshake and then uses its own message format over the connection.

## 6. Which one should we choose?

| Situation | Good starting choice | Why |
|---|---|---|
| Check a report every few minutes | Polling | Simple and infrequent |
| Wait for a job to finish | Long polling or SSE | Server can reply when ready |
| Live order status | SSE | Mostly server-to-client updates |
| Chat application | WebSocket | Both users send messages anytime |
| Live game | WebSocket or UDP-based design | Frequent two-way updates and low delay |

Do not use WebSockets just because the word "real-time" appears in a requirement. Choose the simplest option that meets the actual need.

## 7. How do we handle a connection that breaks?

Phones move between Wi-Fi and mobile networks. Apps go to the background. Batteries run out. Connections can disappear without a clean goodbye.

A good real-time system needs:
- Reconnection after network loss.
- A delay between repeated reconnect attempts.
- A way to know which messages the client has already received.
- A way to fetch missed messages after reconnect.
- A heartbeat to notice connections that are no longer alive.

A **heartbeat** is a small periodic message that helps detect whether a connection is still active.

## 8. What if a user is connected to another server?

Imagine User A is connected to Chat Server 1 and User B is connected to Chat Server 2.

~~~mermaid
flowchart LR
  A["User A"] --> S1["Chat server 1"]
  B["User B"] --> S2["Chat server 2"]
  S1 --> M["Message broker"]
  M --> S2
~~~

If User A sends a message, Server 1 must get it to Server 2 so it can reach User B.

A **message broker** is a system that helps different backend servers exchange messages. We will study brokers later.

This is one reason a real chat system is more than just opening a WebSocket.

## 9. Slow clients and memory

Imagine a client has a very slow Internet connection. The server keeps sending messages, but the client cannot receive them quickly.

If the server stores every pending message in memory without a limit, memory can keep growing.

A good system should:
- Limit how many messages are waiting for each client.
- Save important messages in a database or message system.
- Drop old temporary updates when safe.
- Disconnect a client that remains too slow.
- Let it reconnect and fetch missed messages.

This is called **backpressure**: when the receiver is slow, the sender must slow down or stop adding more work.

## 10. Simple interview design: live order tracking

Requirement: A customer should see order status updates without refreshing the page.

A simple design:

~~~mermaid
flowchart TD
  A["Restaurant / delivery service"] --> B["Order service"]
  B --> C["Event publisher"]
  C --> D["Live update service"]
  D --> E["Customer app using SSE"]
  E --> F["Show new order status"]
~~~

Step by step:
1. Restaurant updates the order status.
2. Order service saves the new status.
3. It publishes an update.
4. Live update service sends it to the customer's open connection.
5. App updates the screen.

The database remains the reliable source of the order's current status. The live connection is just a way to deliver updates quickly.

## 11. Interview questions with simple answers

**Q1. What is polling?**  
The client asks the server repeatedly whether anything has changed.

**Q2. What is long polling?**  
The client asks once, and the server waits before replying until there is an update or timeout.

**Q3. What is SSE?**  
A way for a server to send a stream of updates to a client over HTTP.

**Q4. What is WebSocket?**  
A persistent two-way connection where both client and server can send messages.

**Q5. Why is WebSocket useful for chat?**  
Both users can send messages at any time, and the server can push incoming messages immediately.

**Q6. What happens when a mobile network changes?**  
The connection may break. The app should reconnect and fetch messages or updates it missed.

## 12. Exercises with answers

### Exercise 1: Live cricket score

**Question:** The app only needs to receive score updates. What would you consider?

**Answer:** SSE is a good simple option because updates mainly travel from server to client. Polling may be enough if updates are infrequent and a delay is acceptable.

### Exercise 2: Chat application

**Question:** Which connection style is a good fit?

**Answer:** WebSockets are a common fit because both sides can send messages at any time. The system still needs storage, delivery rules, reconnect handling and message IDs.

### Exercise 3: 50,000 users poll every 10 seconds

**Question:** How many requests per second does this create?

**Answer:** 50,000 ÷ 10 = 5,000 requests per second, even if no data changes.

### Exercise 4: User reconnects after being offline

**Question:** How can the app receive missed messages?

**Answer:** Give every durable message an ID. The app remembers the last message it received. After reconnecting, it asks the server for messages after that ID.

## 13. What you should be able to explain

- Why apps need live updates.
- Polling versus long polling.
- SSE versus WebSockets.
- Why chat commonly uses WebSockets.
- Why a connection can break.
- How to reconnect and recover missed messages.
- Why slow clients need limits.

## 14. Chapter recap

Polling means the client keeps asking. Long polling means the server waits before replying. SSE lets the server send updates over an HTTP stream. WebSockets let both sides send messages over a long-lived connection.

The right choice depends on whether updates go one way or both ways, how quickly they are needed, and how much complexity the system can support.
