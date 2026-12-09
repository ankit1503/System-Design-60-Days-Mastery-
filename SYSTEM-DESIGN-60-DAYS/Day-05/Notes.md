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
