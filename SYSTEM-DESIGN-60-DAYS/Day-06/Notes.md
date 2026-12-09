# Day 06 — DNS, HTTP, HTTPS and TLS

**Chapter standard:** standalone textbook chapter with first-principles explanation, practical system-design context, worked examples, interview questions, exercises and primary references.

## 1. What happens when a user opens a website?

A browser needs to turn a human-readable name into an address, establish a secure connection, send an HTTP request and interpret the response. Each step has latency and failure modes.

## 2. DNS

The Domain Name System maps names such as `shop.example.com` to records such as A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail routing), TXT (text/policy) and NS (authoritative name server).

A simplified lookup:
1. The client checks its local/browser/OS cache.
2. If not found, it asks a recursive resolver.
3. The resolver may consult root, TLD and authoritative name servers.
4. The answer is cached according to TTL and returned to the client.

DNS is distributed and cached. A DNS change is not necessarily visible everywhere immediately because resolvers may retain previous answers until their TTL expires. Low TTL can improve agility but increases lookup traffic and dependence on resolvers.

## 3. HTTP request/response

HTTP is an application protocol with a request and response. A request has a method, target, headers and optional body. A response has a status code, headers and optional body.

Common methods:
- GET retrieves a representation and should not change server state.
- POST submits data or requests processing.
- PUT replaces a resource representation and is intended to be idempotent.
- PATCH partially updates a resource.
- DELETE requests removal.

Common status classes: 2xx success, 3xx redirection, 4xx client/request issue, 5xx server/dependency issue. Status semantics matter: 401 means authentication is required/invalid; 403 means the caller is not allowed; 429 indicates rate limiting; 503 indicates temporary service unavailability.

HTTP is stateless at the protocol level: each request carries the information needed to interpret it, though applications may use cookies or tokens to maintain sessions.

## 4. HTTP versions

- HTTP/1.1 commonly uses persistent TCP connections, but parallel requests historically needed multiple connections and application-level head-of-line effects can appear.
- HTTP/2 multiplexes multiple streams over one TCP connection and compresses headers. Packet loss at TCP level can still delay all streams on that connection.
- HTTP/3 uses QUIC over UDP, enabling independent streams and faster connection establishment in suitable conditions. It does not remove network latency or server bottlenecks.

Use version-aware tooling and verify the protocol negotiated by the client and server.

## 5. HTTPS and TLS

HTTPS is HTTP protected by TLS. TLS provides encryption, integrity and server authentication (and optionally client certificate authentication). In a simplified TLS handshake, the client and server negotiate parameters, authenticate the server certificate, establish shared traffic keys and then exchange encrypted application data.

TLS does not make an application secure by itself. The application still needs authorization, input validation, secure cookies, safe token handling, key rotation and protection against business-logic abuse.

## 6. End-to-end request timeline

```mermaid
sequenceDiagram
 participant B as Browser
 participant D as DNS Resolver
 participant S as Server
 B->>D: Resolve shop.example.com
 D-->>B: IP address (cached by TTL)
 B->>S: TCP/QUIC connection
 B->>S: TLS handshake
 B->>S: HTTP GET /products
 S-->>B: HTTP 200 + response
```

The diagram is conceptual: HTTP/3 uses QUIC rather than a separate TCP connection, and TLS is integrated with QUIC.

## 7. Cache and connection implications

DNS caching reduces lookup work but can delay failover. HTTP caching uses Cache-Control, validators such as ETag, and conditional requests. Connection reuse avoids repeating connection and TLS setup. Compression reduces bytes but consumes CPU. Every optimization trades resources and freshness.

## 8. Practical lab

Run:
- `dig example.com A` or `nslookup example.com` to inspect DNS.
- `curl -v --http1.1 https://example.com`
- `curl -v --http2 https://example.com` if curl supports HTTP/2.
- Browser developer tools to inspect request headers, response headers, cache behavior and timing.
- `openssl s_client -connect example.com:443 -servername example.com` to inspect a TLS certificate chain.

Record DNS, connect, TLS, time-to-first-byte and total times. Do not assume every network supports every HTTP version.

## 9. Interview questions

1. Why does DNS use caching? To reduce lookup latency and resolver load; TTL controls cache lifetime.
2. Why can DNS failover be slow? Resolvers may cache old answers until TTL expiry, and client behavior varies.
3. What does HTTPS add? TLS encryption, integrity and server authentication.
4. Does TLS prove the user is authorized? No; authentication and authorization are application concerns.
5. What is the difference between HTTP/2 and HTTP/3? HTTP/2 multiplexes streams over TCP; HTTP/3 uses QUIC over UDP with independent stream behavior.
6. What does idempotent mean? Repeating the same operation has the same intended effect as performing it once.
7. What is an ETag? A representation validator used for conditional requests and cache revalidation.
8. Why reuse connections? It reduces handshake and setup overhead, though connections still need lifecycle management.

## 10. Assignments and answers

**A.** A DNS record is changed but some users still reach the old server. Why?  
**Answer:** Resolver/client caches may hold the previous answer until TTL expiry. Also consider authoritative propagation, negative caching and application-level connection reuse.

**B.** A service returns 401 to a valid logged-in user who lacks the required role. Is that ideal?  
**Answer:** Usually 403 is more appropriate for an authenticated principal lacking permission; 401 is for missing/invalid authentication credentials.

**C.** The TLS certificate is valid, but an attacker can call another user's order endpoint. Why?  
**Answer:** TLS secures the channel; it does not enforce object-level authorization. The server must verify the authenticated user owns or may access the requested order.

## Further reading
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 1034 — DNS Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — DNS Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)

## Self-check
- [ ] I can explain DNS resolution and TTL.
- [ ] I can read an HTTP request and response.
- [ ] I can distinguish HTTP/1.1, HTTP/2 and HTTP/3.
- [ ] I can explain what TLS guarantees and what it does not.
- [ ] I can measure DNS, connection, TLS and server timing.
