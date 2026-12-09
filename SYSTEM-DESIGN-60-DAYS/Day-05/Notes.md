# Day 05 — Networking Foundations: IP, TCP, UDP, Ports and Sockets

**Learning outcome:** Trace a request from an application to a remote server, explain the role of IP addresses and ports, compare TCP and UDP, and reason about latency, packet loss and connection behavior.

## 1. Why system designers need networking

A distributed system is a collection of processes that communicate over a network. A function call inside one process is usually local and has predictable execution semantics. A network call can be delayed, lost, duplicated by retries, rejected, or return after the caller's deadline. The remote process may have completed an operation even when the caller never received the response.

This is why networking is not just an implementation detail. It shapes API design, timeout policy, retries, consistency, failure handling and capacity.

## 2. The layers: a useful mental model

A simplified view of a request:

```mermaid
flowchart TB
 A[Application: HTTP / gRPC] --> T[Transport: TCP / UDP / QUIC]
 T --> N[Network: IP routing]
 N --> L[Link: Ethernet / Wi-Fi]
 L --> P[Physical: radio / cable / fiber]
```

- **Application layer:** meaning of the message, such as HTTP request or DNS query.
- **Transport layer:** communication between processes, including ports, reliability and congestion behavior.
- **Network layer:** addressing and routing packets between networks.
- **Link layer:** delivery over a local network hop.
- **Physical layer:** electrical, optical or radio transmission.

This model is a teaching abstraction; real protocol stacks have details that do not map perfectly to a strict five-layer diagram.

## 3. IP addresses, routing and ports

An IP address identifies a network interface/addressable endpoint for routing. A router forwards packets toward a destination network. A **port** identifies a transport-layer endpoint on a host, allowing multiple applications to use the same IP address.

A TCP connection is commonly identified by a tuple:
- source IP;
- source port;
- destination IP;
- destination port;
- transport protocol.

A server might listen on TCP port 443 for HTTPS. Many client devices can connect to the same server IP and port because each client connection has a different source address/port tuple.

A socket is the operating-system abstraction applications use to send and receive data over a transport endpoint.

## 4. TCP: reliable ordered byte stream

TCP provides a connection-oriented, reliable, ordered byte stream. Applications do not receive “messages” automatically: they receive bytes and must define message framing at the application layer.

### Connection establishment

A typical TCP three-way handshake:
1. Client sends SYN.
2. Server replies SYN-ACK.
3. Client sends ACK.

The handshake establishes connection state and initial sequence numbers. It does not mean the application request has completed.

```mermaid
sequenceDiagram
 participant C as Client
 participant S as Server
 C->>S: SYN
 S-->>C: SYN + ACK
 C->>S: ACK
 Note over C,S: TCP connection established
 C->>S: Application bytes
 S-->>C: Response bytes + ACKs
```

### What TCP gives you

- **Reliable delivery:** lost segments are retransmitted.
- **In-order byte stream:** bytes are presented in order.
- **Flow control:** receiver advertises how much data it can accept.
- **Congestion control:** sender adapts to network congestion.
- **Connection state:** both endpoints maintain state for the connection.

### What TCP does not give you

- It does not guarantee that the remote application processed a request.
- It does not guarantee low latency.
- It does not know your business-level message boundaries.
- It does not make a distributed operation exactly once.
- A successful send does not prove the server committed the transaction.

If a payment request times out, the TCP connection may have failed after the payment provider processed the payment. The application needs idempotency and status reconciliation.

## 5. UDP: datagrams without TCP's delivery guarantees

UDP sends independent datagrams without establishing a TCP-style connection. It does not provide built-in retransmission, ordered delivery or congestion control equivalent to TCP's mechanisms.

Applications may choose UDP when low overhead, multicast, or application-controlled reliability is useful. Examples include real-time voice/video, DNS in common deployments, telemetry and protocols built above UDP.

UDP does not mean “always faster.” Packet loss, congestion, NAT traversal and application-level recovery still matter. Modern protocols such as QUIC use UDP as a substrate while implementing reliability, congestion control and streams at a higher layer.

### TCP vs UDP

| Property | TCP | UDP |
|---|---|---|
| Communication model | Connection-oriented byte stream | Datagram messages |
| Built-in ordered delivery | Yes | No |
| Built-in retransmission | Yes | No |
| Flow/congestion control | Yes | Not provided in TCP form; app/protocol must handle congestion responsibly |
| Message boundaries | Not preserved | Datagram boundaries preserved |
| Typical use | HTTP/1.1, HTTP/2, database connections | DNS, real-time media, QUIC substrate |

Choose based on application semantics, not a simplistic “TCP is slow, UDP is fast” rule.

## 6. Latency components

Network latency is not only geographic distance. It can include:
- DNS resolution;
- connection establishment;
- TLS handshake;
- propagation delay;
- serialization and queueing in routers;
- congestion and retransmissions;
- server-side queueing and processing;
- response transfer.

A simplified request-time budget:

`End-to-end time = DNS + connection setup + TLS + request transit + server work + response transit`

Connection reuse, HTTP/2 multiplexing, TLS session resumption, regional placement, caching and smaller payloads can reduce parts of this budget. Measure before optimizing.

## 7. Packet loss, retransmission and timeouts

A packet can be dropped due to congestion, wireless interference, routing changes, overloaded network devices or faulty hardware. TCP retransmits lost data, but retransmission adds delay. A connection can appear slow even if the server's CPU is idle.

A timeout is an application decision: the caller stops waiting after a deadline. It does not necessarily cancel work on the remote server. If the client retries immediately, both original and retry may execute. Use:
- end-to-end deadlines;
- bounded retries;
- exponential backoff with jitter;
- idempotency keys for side effects;
- cancellation propagation where supported;
- request tracing and attempt counters.

## 8. Practical lab

Use tools available on your operating system:
- `ping` to observe round-trip time and packet loss (ICMP may be filtered).
- `traceroute` or `tracert` to inspect network hops.
- `nslookup` or `dig` to inspect DNS.
- `curl -v https://example.com` to observe connection and TLS details.
- `ss -tan` or `netstat` to inspect TCP sockets.
- Wireshark to inspect packet captures in a lab you own or are authorized to analyze.

Record: DNS time, connection time, TLS time, time to first byte and total transfer time. Repeat from different networks and compare. Never capture traffic you are not authorized to inspect.

## 9. Interview questions and answers

**Q1. Why does TCP use a three-way handshake?** It establishes connection state and synchronizes initial sequence numbers in both directions.

**Q2. Is TCP message-oriented?** No. It is a byte stream. Applications need framing such as length-prefix or delimiters.

**Q3. Does TCP guarantee exactly-once processing?** No. It handles transport delivery, not business transaction execution. The application must handle ambiguous outcomes and duplicate requests.

**Q4. When might UDP be appropriate?** When the application benefits from datagrams and can tolerate loss or implement its own recovery, such as real-time media or protocols such as QUIC.

**Q5. What is flow control vs congestion control?** Flow control protects the receiver from being overwhelmed; congestion control adapts sending behavior to network capacity.

**Q6. What happens if the response is lost after the server commits a payment?** The client may time out with an ambiguous result. Retry using the same idempotency key or query transaction status.

**Q7. Why can network latency rise when server CPU is low?** Queueing, packet loss, retransmission, DNS/TLS, network congestion, downstream wait or connection-pool saturation may dominate.

**Q8. What is a port?** A transport-layer identifier for a process endpoint on a host.

## 10. Assignments with worked answers

**A.** Explain why a TCP connection that successfully sends a payment request does not prove payment success.

**Answer:** TCP confirms transport-level byte delivery/acknowledgement, not application commit. The server can fail after receiving bytes, or the response can be lost after commit. Use application acknowledgements, idempotency and status lookup.

**B.** A real-time voice stream loses occasional packets. Why might UDP be chosen over TCP?

**Answer:** Waiting for retransmission of an old voice packet can be worse than a small audio gap because the packet may arrive too late to be useful. The media application can use jitter buffers, concealment and adaptive bitrate. UDP is not automatically reliable or congestion-safe; the application must behave responsibly.

**C.** A mobile app has a 1.5-second timeout and retries a checkout request. What is the risk?

**Answer:** The first request may still be executing or may already have committed. The retry can create a duplicate order or charge. Use an idempotency key and a server-side durable request record; use a deadline and bounded backoff.

## 11. Further reading

- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 9000 — QUIC Transport](https://www.rfc-editor.org/rfc/rfc9000)
- [Cloudflare Learning Center — What is TCP/IP?](https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/)
- [Google SRE Books](https://sre.google/books/) — network failure and distributed system behavior.

## 12. Self-check

- [ ] I can explain IP, ports, routing and sockets.
- [ ] I can draw the TCP handshake.
- [ ] I can compare TCP, UDP and QUIC.
- [ ] I understand that transport delivery is not business-level exactly-once execution.
- [ ] I can break down network latency and use basic diagnostic tools.
- [ ] I can explain timeouts, retries and idempotency.

**Key takeaway:** networks are unreliable from the application's point of view. Design every remote call with deadlines, ambiguity and partial failure in mind.


---

# Textbook expansion: from packets to production systems

The earlier sections introduce the vocabulary. This expansion connects the concepts to the behavior you will observe when building and debugging real services.

## 18. A complete connection lifecycle

A server socket and a connected socket are different objects conceptually. The listening socket represents the service endpoint. When a client connects, the kernel creates connection state and accept() returns a connected socket for that specific client. The listening socket remains available for other clients.

~~~mermaid
flowchart TD
  A["Server process starts"] --> B["socket()"]
  B --> C["bind(local IP, port)"]
  C --> D["listen()"]
  D --> E["accept() blocks or awaits"]
  F["Client calls connect()"] --> G["TCP handshake"]
  G --> H["Connection enters accept queue"]
  H --> E
  E --> I["Connected socket returned"]
  I --> J["Application reads/writes bytes"]
  J --> K["Shutdown / close"]
~~~

The kernel manages connection state, retransmission, packet ordering, and receive/send buffers. The application manages the meaning of the bytes: framing, authentication, request parsing, and business operations.

### Backlog and overload

The listen backlog relates to pending connections that have completed or are completing the handshake but have not yet been accepted by the application. Exact queue behavior and limits are OS-specific. If the application cannot accept quickly enough, clients may see delays, resets, or connection failures. A healthy TCP handshake does not guarantee the application has capacity to process requests.

## 19. What a socket actually represents

A socket is not simply a port. It is a kernel-managed communication endpoint with state and buffers.

For a TCP server:
- The listening socket is bound to a local address and port.
- Each accepted connection has its own connection state and local/remote endpoint tuple.
- Many accepted sockets can share the same local server port.
- The kernel buffers incoming and outgoing bytes.
- The application must read incoming bytes and handle partial reads.

This is why a server can listen on TCP port 8080 and handle thousands of clients concurrently: the local port is shared by many distinct connections, each distinguished by its peer endpoint.

### Blocking and non-blocking I/O

**Blocking I/O:** A read can wait until data is available, an error occurs, or the peer closes. Simple to program, but one blocked thread per connection can become expensive at high concurrency.

**Non-blocking I/O:** A read returns immediately if it cannot proceed. The application uses readiness notification or asynchronous runtimes to manage many connections.

**Readiness APIs:** select, poll, epoll (Linux), and kqueue (BSD/macOS) notify an event loop that a socket can likely be read or written without blocking.

**Async/await:** A runtime can suspend a task while waiting for I/O and resume it when the socket becomes ready. This does not make the network operation instantaneous; it makes waiting cheaper than dedicating one operating-system thread to every socket.

~~~mermaid
flowchart LR
  A["10,000 client sockets"] --> B["Event loop / readiness poller"]
  B --> C["Ready socket events"]
  C --> D["Worker tasks process available bytes"]
  D --> E["Responses queued for write"]
  E --> B
~~~

## 20. TCP buffers, backpressure and slow consumers

TCP has send and receive buffers. If the server application produces data faster than the client can consume it, the sender's buffers can fill. If the receiver application does not read, the advertised receive window can shrink and eventually close.

This creates a useful backpressure signal, but it does not solve every memory problem. An application may still queue megabytes in its own user-space buffers before passing data to TCP.

A safe service should:
- Bound per-connection queued bytes.
- Pause reading or producing when downstream capacity is exhausted.
- Set idle and write deadlines.
- Disconnect clients that remain too slow for too long.
- Avoid unbounded in-memory message queues.

**Example:** A video service streams chunks to a client on a weak mobile network. If the application reads a file quickly and places all chunks into an unbounded queue, one slow client can consume large amounts of memory. Instead, use a bounded queue and only read the next chunk when the network writer has capacity.

## 21. Connection pooling and keep-alive

Creating a new TCP connection for every small request costs a handshake and, for HTTPS, a TLS handshake. Reusing a connection amortizes this cost.

Connection pooling is common in HTTP clients and database drivers. A pool generally manages:
- Maximum total connections.
- Maximum idle connections.
- Idle timeout.
- Connection lifetime.
- Validation of stale connections.
- Per-host limits.

A pooled connection can become stale if a server, proxy, NAT, or mobile network silently drops it. The first request after an idle period may fail. Robust clients handle this by discarding the broken connection and retrying only when the operation is safe or idempotent.

Do not create unlimited connections to improve concurrency. More connections can increase server memory, file descriptor usage, TLS work, and contention.

## 22. Network limits and resource exhaustion

Each connection consumes resources:
- File descriptor on the process.
- Kernel socket state and buffers.
- Memory in the application.
- Potential worker/task state.
- Load-balancer and NAT state.
- TLS cryptographic state, if encrypted.

A service can fail before CPU reaches 100%. Monitor:
- Open file descriptors.
- Established connections.
- SYN backlog and accept queue pressure.
- TIME_WAIT and CLOSE_WAIT counts.
- Socket memory.
- Connection creation rate.
- Connection errors and timeouts.

**CLOSE_WAIT** often means the peer sent FIN and the local application has not closed its socket yet. A large persistent count can indicate that application code is not closing connections. **TIME_WAIT** is expected after active close and has a different meaning.

## 23. MTU, fragmentation and packet size

MTU (Maximum Transmission Unit) is the maximum packet/frame payload supported by a link at a particular layer. Ethernet commonly uses an IP MTU of 1500 bytes, though paths and technologies vary.

If a packet is too large for a link:
- IPv4 routers may fragment packets when permitted, although fragmentation is generally undesirable.
- IPv6 routers do not fragment packets in transit; the sender is expected to adapt using Path MTU Discovery.
- Tunnels and VPNs add headers and can reduce effective MTU.

A classic production symptom is that small requests work but large uploads or TLS handshakes stall. This can indicate a path MTU or blocked ICMP problem. Avoid randomly lowering MTU as a first response; measure and confirm the path behavior.

## 24. NAT and ephemeral port exhaustion

A client opening many outbound connections uses ephemeral source ports. NAT devices maintain mappings between private and public address/port tuples. Very high connection churn can exhaust available port mappings or create large connection-tracking tables.

Typical causes:
- Creating a fresh connection per request.
- Retrying aggressively during an outage.
- Too many short-lived connections to one destination.
- Leaked connections that are never closed.

Mitigations include connection pooling, bounded concurrency, keep-alive, retry budgets, exponential backoff with jitter, and sensible idle timeouts.

## 25. A safer length-prefixed protocol

A binary protocol might define:
- First 4 bytes: unsigned big-endian payload length.
- Next N bytes: UTF-8 JSON payload.
- Maximum payload: 1 MiB.

The receiver must validate the length **before** allocating the payload buffer.

~~~python
import json
import struct

MAX_FRAME = 1024 * 1024

def recv_frame(sock):
    header = recv_exact(sock, 4)
    (length,) = struct.unpack("!I", header)

    if length > MAX_FRAME:
        raise ValueError("frame exceeds maximum allowed size")

    payload = recv_exact(sock, length)
    return json.loads(payload.decode("utf-8"))

def send_frame(sock, value):
    payload = json.dumps(value, separators=(",", ":")).encode("utf-8")
    if len(payload) > MAX_FRAME:
        raise ValueError("frame exceeds maximum allowed size")

    sock.sendall(struct.pack("!I", len(payload)) + payload)
~~~

This is still a teaching example. Production code should also validate the decoded schema, enforce timeouts, handle malformed JSON, authenticate peers, and decide how protocol errors close the connection.

## 26. Failure diagnosis: a layered decision tree

~~~mermaid
flowchart TD
  A["Request fails"] --> B{"Hostname resolves?"}
  B -->|No| C["Check resolver, records, TTL, split DNS"]
  B -->|Yes| D{"Can transport connect?"}
  D -->|No| E["Check route, firewall, listener, port, backlog"]
  D -->|Yes| F{"TLS succeeds?"}
  F -->|No| G["Check certificate, hostname, trust, protocol"]
  F -->|Yes| H{"Application responds?"}
  H -->|No| I["Check HTTP status, proxy, server logs, dependencies"]
  H -->|Yes| J["Measure latency, payload, retries and saturation"]
~~~

This sequence prevents a common debugging mistake: investigating database code when the client cannot resolve the hostname, or investigating DNS when the service is returning HTTP 500.

## 27. Practical experiments

Run these experiments on a machine you control:

1. Start the sample server and connect from the same machine using loopback.
2. Bind the server to 0.0.0.0 and connect from another machine on the same trusted LAN. Do not expose an unauthenticated test server to the public Internet.
3. Stop the server and compare connection-refused behavior with a firewall rule that silently drops traffic.
4. Send a payload larger than the server's first recv buffer and observe why one read is not a complete-message guarantee.
5. Add a client timeout and make the server delay its response.
6. Open several connections and inspect them with ss -tan.
7. Keep a client connected but stop reading server output; observe how backpressure eventually affects the sender.
8. Compare one-request-per-connection with connection reuse in an HTTP client.

Record the observed result, OS, command, and interpretation. Networking behavior can vary by OS and firewall configuration.

## 28. Extended interview questions

**Q9. Why can many clients connect to one server port?**  
A listening TCP socket accepts new connections. Each established connection has a distinct five-tuple, so the kernel can demultiplex traffic to the correct connected socket even though all connections share the same local port.

**Q10. What is the difference between CLOSE_WAIT and TIME_WAIT?**  
CLOSE_WAIT means the remote peer has closed its sending direction and the local application has not completed its close. TIME_WAIT is retained by the active closer after the close exchange to handle delayed packets. A large CLOSE_WAIT population often points to an application lifecycle bug; TIME_WAIT can be normal under connection churn.

**Q11. Why is connection pooling useful?**  
It reduces handshake overhead, TLS negotiation cost, connection churn, and load on servers and NAT devices. Pools must still handle stale connections, limits, and idle timeouts.

**Q12. Why can a service have low CPU but still reject connections?**  
It may be limited by file descriptors, memory, socket buffers, connection tracking, accept backlog, worker limits, or a dependency rather than CPU.

**Q13. Why can small requests work while large requests hang?**  
Possible causes include MTU/PMTU issues, buffering, proxy body limits, application timeouts, memory pressure, and flow-control behavior. Test the path and inspect each layer.

**Q14. What is backpressure?**  
A mechanism by which a slower downstream consumer causes an upstream producer to slow down or stop producing, preventing unbounded buffering and memory growth.

## 29. Additional assignments with worked answers

### Assignment 5 — Estimate connection state

**Question:** A service receives 2,000 new TCP connections per second. Why might connection reuse matter even if average request processing is fast?

**Worked answer:** Every new connection requires kernel state, handshake packets, socket lifecycle work, and possibly TLS negotiation. At 2,000 connections per second, connection churn can create substantial CPU, memory, file descriptor, NAT, and TIME_WAIT pressure. Reusing connections reduces setup overhead and resource churn. The correct pool size still depends on concurrency, request duration, server limits, and load-balancer behavior.

### Assignment 6 — Diagnose a growing CLOSE_WAIT count

**Question:** A service has thousands of CLOSE_WAIT sockets.

**Worked answer:** The peer has sent FIN, but the local application has not closed its socket. Inspect code paths after EOF, exceptions, cancellation, and request completion. Ensure sockets are closed in finally/context-manager paths. Do not attempt to solve this by changing TIME_WAIT settings; these are different states.

### Assignment 7 — Design a bounded message writer

**Question:** A chat gateway sends messages to mobile clients. Some clients are slow. What should happen when a client's outgoing queue is full?

**Worked answer:** The queue must have a strict byte/message limit. The service can pause upstream consumption, drop replaceable ephemeral updates, persist durable messages for later delivery, or disconnect the slow client and allow reconnection. The correct policy depends on whether a message is durable or ephemeral. Never allow an unbounded queue per connection.

### Assignment 8 — Explain why a TCP ACK is not a payment receipt

**Worked answer:** The ACK is generated by the transport stack when bytes are received. The application may not yet have parsed the request, committed a transaction, or contacted the payment provider. The client needs an application response and a durable operation identifier; for safe retry, it needs idempotency and reconciliation.

## 30. Final mastery checklist

You should be able to draw the packet path without notes, explain encapsulation, distinguish MAC/IP/port, explain ARP versus DNS, draw the TCP handshake and close, explain flow control versus congestion control, describe UDP's trade-offs, write a socket server that handles partial reads, explain why framing is needed, and diagnose DNS/connect/TLS/application failures as separate stages.

If any one of these is unclear, revisit that section and perform the lab. Memorizing definitions is not enough; you should be able to predict what the operating system and application will do when a packet is delayed, a peer disconnects, or a consumer becomes slow.
