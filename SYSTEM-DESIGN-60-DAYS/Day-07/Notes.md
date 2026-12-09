# Day 07 — API Design: REST, GraphQL and gRPC

**Chapter standard:** standalone textbook chapter with first-principles explanation, practical system-design context, worked examples, interview questions, exercises and primary references.

## 1. API as a contract

An API is a contract between a caller and a service. It defines operations, inputs, outputs, errors, authentication, compatibility and performance expectations. A good API makes correct use easy and invalid use difficult.

Before choosing REST, GraphQL or gRPC, clarify the clients (browser, mobile, internal service, partner), data shape, latency budget, streaming needs, compatibility requirements and operational constraints.

## 2. REST

REST is an architectural style built around resources and representations. HTTP provides methods, status codes, headers, caching and conditional requests. A practical resource-oriented API might be:
- `GET /v1/products/123`
- `POST /v1/orders`
- `GET /v1/orders/456`
- `PATCH /v1/users/me`

Use nouns for resources and HTTP methods for operation semantics. A create request should validate inputs and return a resource identifier. Errors should have stable machine-readable codes and human-readable messages.

Idempotency:
- GET, PUT and DELETE are defined as idempotent in HTTP semantics (the intended effect of repeating is the same).
- POST is not inherently idempotent. For payments or order creation, accept an idempotency key and persist the result associated with it.

Pagination: offset pagination is simple but can become slow and unstable when rows are inserted/deleted. Cursor/keyset pagination uses a stable ordered key such as `created_at,id` and works better for large changing datasets.

Versioning: prefer compatible additive changes where possible. Removing fields or changing meanings can break clients. Use explicit API versions when incompatible changes are unavoidable and publish a deprecation policy.

## 3. GraphQL

GraphQL exposes a typed schema and lets clients request a shaped graph of data. It is useful when many clients need different combinations of data and over-fetching/under-fetching is costly.

Strengths:
- client-selected fields;
- typed schema and introspection;
- one endpoint can compose multiple data sources;
- subscriptions can model updates in supported implementations.

Costs and risks:
- resolver fan-out and N+1 queries;
- query complexity and depth abuse;
- caching is less straightforward than simple GET resource caching;
- authorization must be enforced at object/field boundaries;
- schema evolution and observability need discipline.

Use batching/data-loader patterns to combine repeated lookups. Set query depth/complexity limits and timeouts.

## 4. gRPC

gRPC is an RPC framework commonly using Protocol Buffers and HTTP/2. It supports unary calls and client/server/bidirectional streaming. It is well suited to typed service-to-service contracts, efficient serialization and streaming.

Protocol Buffers use field numbers as part of the wire format. Do not reuse deleted field numbers; evolve schemas compatibly. Define deadlines, cancellation and status semantics. gRPC is not automatically the best public browser API; browser support and gateway requirements matter.

## 5. Comparison

| Dimension | REST | GraphQL | gRPC |
|---|---|---|---|
| Typical interface | HTTP resources | Typed query graph | Typed RPC methods |
| Payload | Usually JSON | Usually JSON | Protobuf by default |
| Client controls fields | Limited by endpoint | Yes | Defined by method schema |
| Streaming | Possible, not core | Subscriptions vary | First-class streaming |
| Browser ergonomics | Excellent | Excellent with client tooling | Often needs gRPC-Web/gateway |
| Caching | HTTP caching works naturally | Requires query-aware strategy | Usually application/proxy strategy |

## 6. Example: product detail

REST:
`GET /products/42` returns product data. Separate calls may retrieve reviews and seller information.

GraphQL:
`query { product(id:"42") { name price seller { name } reviews(first:5) { rating } } }`

gRPC:
`GetProduct(GetProductRequest{id:42}) returns Product`

The best choice depends on caller needs, internal topology and operational constraints, not fashion.

## 7. API architecture and request flow

```mermaid
flowchart LR
 C[Web / Mobile / Service] --> G[Gateway]
 G --> A[API handler]
 A --> D[(Domain service / database)]
 A --> X[Other service]
 A --> O[Metrics, logs, traces]
```

Document authentication, authorization, rate limits, idempotency, timeout/deadline, retry semantics, pagination, error codes and version compatibility.

## 8. Practical lab

Design a simple order API:
- create order with idempotency key;
- retrieve order by ID;
- list orders with cursor pagination;
- cancel order with state validation.

Implement one endpoint using a framework you know. Add tests for malformed input, unauthorized access, duplicate create, invalid state transition, pagination stability and timeout behavior.

## 9. Interview questions

1. When choose REST? Resource-oriented public APIs, browser compatibility and HTTP caching.
2. When choose GraphQL? Many clients need different data shapes and composition justifies resolver complexity.
3. When choose gRPC? Typed internal RPC, efficient serialization and streaming.
4. How prevent GraphQL N+1? Batch resolver lookups, data loaders, query planning and complexity limits.
5. How make POST idempotent? Client-supplied key, durable key/result record and atomic association with the business operation.
6. Offset vs cursor pagination? Offset is simple but unstable/expensive at scale; cursor uses a stable ordered position.
7. What is a deadline? The latest time by which a call is useful; propagate remaining budget to downstream calls.
8. How evolve Protobuf safely? Add optional fields with new numbers, preserve old field numbers, and avoid incompatible type/semantic changes.

## 10. Assignments with answers

**A.** A mobile app and a web app need different combinations of product, seller and review fields. Which API style might help?  
**Answer:** GraphQL can reduce over-fetching by letting clients request specific fields, provided query complexity, authorization and caching are handled.

**B.** A payment create endpoint times out, then client retries. What is required?  
**Answer:** An idempotency key with a durable server-side record and safe atomic processing; a retry must return the original operation result rather than create a second charge.

**C.** A service needs bidirectional streaming between two backend components.  
**Answer:** gRPC streaming is a strong candidate; define flow control, deadlines, reconnect semantics and message ordering.

## Further reading
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [GraphQL specification](https://spec.graphql.org/)
- [gRPC documentation](https://grpc.io/docs/)
- [Protocol Buffers documentation](https://protobuf.dev/)
- [Fielding's REST dissertation](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)

## Self-check
- [ ] I can design a resource-oriented REST API.
- [ ] I understand GraphQL resolver and N+1 risks.
- [ ] I can explain gRPC/Protobuf and streaming.
- [ ] I can design idempotency and cursor pagination.
- [ ] I can justify API choice from client and workload requirements.
