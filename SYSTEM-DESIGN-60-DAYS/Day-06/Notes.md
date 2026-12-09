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


---

# Textbook expansion: DNS, HTTP and TLS in production

## 14. DNS resolution in more detail

A client usually does not contact a root DNS server directly. The operating system's stub resolver asks a configured recursive resolver. That resolver may already have the answer cached. If not, it follows referrals through the DNS hierarchy and caches the result.

### Recursive versus iterative resolution

- **Recursive query:** The client asks the resolver to return the final answer or an error.
- **Iterative query:** A DNS server can return the best referral it has, directing the requester to another server.

The recursive resolver performs iterative queries to root, TLD, and authoritative servers on behalf of the client.

~~~mermaid
sequenceDiagram
  participant Stub as Device stub
  participant Rec as Recursive resolver
  participant Root as Root server
  participant TLD as TLD server
  participant Auth as Authoritative server
  Stub->>Rec: Recursive query for api.example.com A
  Rec->>Root: Iterative query
  Root-->>Rec: Referral to .com
  Rec->>TLD: Iterative query
  TLD-->>Rec: Referral to example.com NS
  Rec->>Auth: Query A record
  Auth-->>Rec: A record + TTL
  Rec-->>Stub: Final answer
~~~

### Negative caching

Resolvers can cache negative answers, such as a name not existing (NXDOMAIN), according to zone data and DNS rules. If a record is created immediately after a negative answer was cached, some clients may continue seeing the negative answer until the cache expires.

### CNAME chains and record ownership

A CNAME says one DNS name is an alias for another name. The resolver follows the chain to find the target record. A CNAME generally cannot coexist with other ordinary data at the same owner name, which is why zone apex aliasing is often implemented through provider-specific mechanisms rather than a literal CNAME.

### DNS-based load distribution

DNS can return multiple IP addresses or steer users toward regional endpoints. It is useful for coarse traffic steering, but it is not a precise per-request load balancer:
- Resolvers and clients cache answers.
- A resolver may serve many users.
- Health-check changes are not instantly visible everywhere.
- Existing TCP connections are unaffected by a changed DNS answer.

Use DNS for discovery and broad routing; use load balancers and application-level mechanisms for finer-grained traffic distribution.

## 15. DNS security and privacy

DNSSEC allows validating resolvers to verify that DNS data is authentic and has not been modified in transit or by an unauthorized source, using a chain of signatures. DNSSEC does **not** encrypt the query name.

DNS over TLS (DoT) and DNS over HTTPS (DoH) encrypt the channel between the client and resolver. They protect query privacy on that link, but the resolver still sees the names being queried.

Security points:
- Protect authoritative DNS account credentials and registrar access.
- Use registrar and DNS-provider account MFA.
- Monitor unexpected record changes.
- Understand DNSSEC signing and key rollover.
- Avoid assuming DoH/DoT hides queries from the selected resolver.
- Treat DNS answers as inputs, not proof that a service is trustworthy; TLS hostname validation remains important.

## 16. HTTP message framing and connection reuse

HTTP/1.1 commonly uses Content-Length or chunked transfer coding to delimit message bodies. Correct framing matters because a proxy and server must agree where one request ends and the next begins. Ambiguous parsing across intermediaries can lead to request-smuggling vulnerabilities.

For HTTP/1.1:
- Persistent connections allow multiple sequential requests on one TCP connection.
- A client and server must correctly frame each message.
- Connection: close can request that the connection be closed after the response.
- A response body can be absent for some methods/status codes.

Never build an HTTP parser by splitting raw bytes on blank lines and assuming the body is simple text. Use a maintained HTTP library.

## 17. HTTP/2 deep dive: streams, frames and flow control

HTTP/2 divides communication into frames. A connection can carry many logical streams, each with its own stream identifier. Headers are compressed with HPACK. DATA frames carry message body bytes.

~~~mermaid
flowchart TB
  C["One TCP connection"] --> S1["Stream 1: request A"]
  C --> S3["Stream 3: request B"]
  C --> S5["Stream 5: request C"]
  S1 --> F["Interleaved HTTP/2 frames"]
  S3 --> F
  S5 --> F
  F --> TCP["Ordered TCP byte stream"]
~~~

Multiplexing removes the need to serialize whole HTTP requests one after another at the HTTP layer. However, all streams share one TCP connection. If a TCP segment is lost, later bytes cannot be delivered to the HTTP/2 parser until the missing bytes are recovered. This is transport-level head-of-line blocking.

HTTP/2 also has flow control at connection and stream levels. A receiver can limit how much DATA the sender transmits before receiving window updates. Poorly tuned flow control can reduce throughput; unbounded application buffering can still exhaust memory.

## 18. HTTP/3 and QUIC deep dive

QUIC is a transport protocol implemented over UDP. It provides reliable streams, congestion control, encryption integration, and connection migration capabilities. HTTP/3 maps HTTP semantics onto QUIC streams.

Key differences:
- Loss in one QUIC stream does not necessarily block delivery of data on unrelated streams.
- QUIC encrypts most transport control information, reducing some middlebox visibility.
- Connection IDs help identify a connection even when the network path changes.
- QUIC can combine transport and cryptographic handshake work to reduce setup latency in common cases.

QUIC still has congestion control and retransmission. It does not make packet loss disappear, and it does not guarantee lower latency on every network.

## 19. TLS 1.3: keys, certificates and session resumption

TLS uses public-key cryptography during authentication/key agreement and symmetric cryptography for bulk data.

At a high level:
1. Client and server agree on protocol parameters.
2. They perform ephemeral key agreement.
3. They derive symmetric traffic keys.
4. The server proves possession of the private key associated with its certificate.
5. The client validates the certificate chain and requested hostname.
6. Encrypted application data is exchanged.

### Why ephemeral key agreement matters

Ephemeral key agreement can provide forward secrecy: compromise of the server's long-term certificate private key later does not normally reveal previously captured sessions, assuming ephemeral secrets were erased and the algorithm was secure.

### Session resumption

TLS session resumption can reduce the cost of reconnecting by reusing previously established cryptographic context. TLS 1.3 supports PSK-based resumption and 0-RTT data in certain cases. Early data can be replayed, so applications must not use it for operations that are unsafe under replay (such as non-idempotent payments).

### Certificate validation checklist

A client should verify:
- The certificate chain terminates at a trusted root.
- The certificate is valid for the requested hostname.
- The certificate is within its validity period.
- The key usage / extended key usage is appropriate.
- Signature algorithms and key sizes meet policy.
- Revocation/status policy is applied as required by the environment.

Never "fix" certificate errors by disabling validation in production.

## 20. Reverse proxies, gateways and TLS termination

A reverse proxy accepts client traffic and forwards it to an upstream service. It may terminate TLS, route by hostname/path, enforce request limits, compress responses, cache content, and emit access logs.

~~~mermaid
flowchart LR
  C["Client"] -->|"HTTPS"| E["Edge proxy / load balancer"]
  E -->|"HTTP or HTTPS / mTLS"| A["API service"]
  A --> D["Database and dependencies"]
  D --> A
  A --> E
  E --> C
~~~

If TLS terminates at the edge and the edge-to-service hop is plaintext, that internal hop is part of the trust boundary. For sensitive systems, use re-encryption or mutual TLS between services. Ensure forwarded headers such as client IP are trusted only when added by a trusted proxy; clients can forge ordinary headers.

## 21. Timeouts and latency budgets

An API request may incur several distinct waits:
- DNS resolution.
- TCP connection establishment.
- TLS handshake.
- Waiting for connection pool capacity.
- Sending request bytes.
- Waiting for server processing.
- Reading response bytes.

Define an overall deadline and allocate phase-specific timeouts. Example: an operation with a 2-second end-to-end budget cannot safely allow a 2-second connect timeout plus a 2-second read timeout.

Retries consume the same latency budget. Use exponential backoff with jitter and a retry budget. Avoid retries at every layer simultaneously, which can multiply traffic during an outage.

## 22. HTTP cache semantics: a practical decision guide

| Directive | Practical meaning |
|---|---|
| public | Shared caches may store the response, subject to other rules |
| private | Response is intended for a private cache, not shared caches |
| max-age=N | Freshness lifetime in seconds |
| no-cache | May store, but must validate before reuse |
| no-store | Do not store the response |
| must-revalidate | Once stale, revalidation is required before reuse |
| immutable | Representation is not expected to change during freshness lifetime |

Use immutable caching for versioned static assets whose URL changes when the content changes. Avoid public caching for personalized user data. Be precise about Vary headers and cache keys.

### Cache poisoning and privacy risks

If a shared cache ignores a header that changes the response, one user's response may be served to another. Cache keys must account for all representation-varying inputs. Never assume that adding Authorization automatically makes every intermediary behave as intended; define cache policy explicitly.

## 23. Troubleshooting decision tree

~~~mermaid
flowchart TD
  A["User reports API unavailable"] --> B{"DNS answer correct?"}
  B -->|No| C["Inspect resolver, authoritative records, TTL, negative cache"]
  B -->|Yes| D{"TCP / QUIC connection succeeds?"}
  D -->|No| E["Inspect route, firewall, port, listener, edge health"]
  D -->|Yes| F{"TLS certificate and handshake valid?"}
  F -->|No| G["Inspect SNI, hostname, chain, expiry, TLS policy"]
  F -->|Yes| H{"HTTP response received?"}
  H -->|No| I["Inspect proxy timeouts, upstream and application"]
  H -->|Yes| J["Interpret status, headers, body and latency"]
~~~

Commands to collect evidence:

~~~bash
dig api.example.com A
dig api.example.com AAAA
curl -v --connect-timeout 3 https://api.example.com/
openssl s_client -connect api.example.com:443 -servername api.example.com
curl -I https://api.example.com/
~~~

Run tests from the affected network and from a known-good network. A failure only on one mobile carrier may indicate DNS, routing, MTU, IPv6, or middlebox differences.

## 24. Additional interview questions

**Q9. Why is DNS not a precise failover mechanism?**  
Because resolvers and clients cache answers, existing connections remain open, and the time at which a changed answer is observed is not globally synchronized. DNS is useful for broad steering; health-aware load balancers handle more immediate routing decisions.

**Q10. Does DNSSEC encrypt DNS?**  
No. It authenticates DNS data through signatures and a chain of trust. DoT and DoH encrypt the client-to-resolver channel.

**Q11. Why can HTTP/2 experience head-of-line blocking?**  
HTTP/2 multiplexes streams above TCP, but TCP provides one ordered byte stream. Loss of an earlier TCP segment blocks delivery of subsequent bytes on that connection until recovery.

**Q12. Does HTTP/3 eliminate packet loss?**  
No. QUIC still detects loss and retransmits reliable stream data. Its independent streams reduce cross-stream blocking when loss affects one stream's data.

**Q13. What does TLS termination at a load balancer mean?**  
The load balancer completes the client's TLS session, decrypts the HTTP request, and forwards it upstream. The backend hop must be included in the security design.

**Q14. Why is TLS 1.3 0-RTT risky for some APIs?**  
Early data can be replayed. Non-idempotent operations such as creating a payment or transferring money must not be executed without replay-safe design.

**Q15. What is the difference between no-cache and no-store?**  
No-cache permits storage but requires validation before reuse. No-store instructs caches not to store the response.

## 25. Additional assignments with worked answers

### Assignment 5 — A DNS change did not move all users to the new server

**Worked answer:** Check the record TTL, resolver caches, negative caching, application caches, and whether clients reuse existing connections. Verify the authoritative answer separately from the recursive resolver answer. Do not assume changing the authoritative record instantly changes every cached result.

### Assignment 6 — HTTP/2 performs poorly on a lossy mobile network

**Worked answer:** HTTP/2 streams share a TCP connection. Packet loss can block all streams at the transport layer until TCP recovers the missing bytes. Test HTTP/3/QUIC where supported, compare connection setup and tail latency, and monitor fallback behavior. Do not assume protocol change alone fixes server-side bottlenecks.

### Assignment 7 — Design cache policy for three resources

**Worked answer:**
- Public versioned JavaScript asset: long max-age plus immutable, with a content-hashed URL.
- Public product catalogue: short shared freshness plus ETag revalidation.
- Personal banking balance: private/no-store according to sensitivity and product requirements; never allow a shared cache to reuse one user's response for another.

### Assignment 8 — TLS works in a browser but fails in a service client

**Worked answer:** Compare hostname/SNI, trust store, intermediate certificate delivery, system clock, TLS version/cipher policy, proxy settings, and client certificate requirements. Browser and service runtimes may use different trust stores and validation behavior.

## 26. Mastery checklist

You should be able to draw recursive DNS resolution, explain TTL and negative caching, distinguish DNSSEC from DoH/DoT, parse an HTTP request and response, explain method idempotency and status codes, describe HTTP cache directives, compare HTTP/1.1, HTTP/2 and HTTP/3, draw a TLS 1.3 handshake, explain certificate validation and forward secrecy, and debug failures layer by layer.

## 27. Further primary references

- RFC 1034 — Domain Names: Concepts and Facilities: https://www.rfc-editor.org/rfc/rfc1034
- RFC 1035 — Domain Names: Implementation and Specification: https://www.rfc-editor.org/rfc/rfc1035
- RFC 4033 — DNS Security Introduction and Requirements: https://www.rfc-editor.org/rfc/rfc4033
- RFC 7858 — DNS over TLS: https://www.rfc-editor.org/rfc/rfc7858
- RFC 8484 — DNS over HTTPS: https://www.rfc-editor.org/rfc/rfc8484
- RFC 9110 — HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110
- RFC 9112 — HTTP/1.1: https://www.rfc-editor.org/rfc/rfc9112
- RFC 9113 — HTTP/2: https://www.rfc-editor.org/rfc/rfc9113
- RFC 9114 — HTTP/3: https://www.rfc-editor.org/rfc/rfc9114
- RFC 8446 — TLS 1.3: https://www.rfc-editor.org/rfc/rfc8446
