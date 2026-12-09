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


---

# Textbook expansion: API contracts, implementation and operating at scale

## 16. Start API design with use cases, not endpoint names

Before writing routes, list the actors, use cases, business rules, and invariants.

For an order service:

| Actor | Use case | Important invariant |
|---|---|---|
| Customer | Create order | Customer can order only sellable items |
| Customer | Read order | Customer can read only their own order |
| Customer | Cancel order | Cancellation allowed only in defined states |
| Payment service | Update payment result | One payment attempt has one final outcome |
| Warehouse | Reserve inventory | Stock cannot be oversold |
| Support agent | Inspect order | Access follows staff authorization policy |

An invariant is a rule that must remain true even when requests race or services fail. Examples:
- Quantity must be positive.
- A paid order must have a successful payment record.
- A cancelled order must not later become shipped.
- The same idempotency key cannot create two logical orders.

The API contract should make invalid transitions explicit rather than leaving behavior to accidental database implementation.

## 17. Resource modeling and relationships

A resource is a concept with identity and lifecycle. Avoid flattening every relationship into one giant response or one overloaded endpoint.

Example resource graph:

~~~mermaid
erDiagram
  CUSTOMER ||--o{ ORDER : places
  ORDER ||--|{ ORDER_ITEM : contains
  PRODUCT ||--o{ ORDER_ITEM : referenced_by
  ORDER ||--o{ PAYMENT_ATTEMPT : has
  ORDER ||--o{ SHIPMENT : fulfilled_by
~~~

An order item should usually preserve a snapshot of product name and price at the time of purchase. If it only points to the current product record, historical order details can change when the catalogue is edited.

### Resource identity

Use stable identifiers. Do not expose sequential database IDs if they reveal sensitive volume or enable easy enumeration without authorization. Random IDs reduce guessability but do not replace authorization checks.

## 18. State transitions and concurrency

A state machine is more reliable than scattered boolean flags.

Suppose two clients attempt to cancel and pay for the same order concurrently. The API needs a defined winner and an atomic state transition.

~~~mermaid
sequenceDiagram
  participant C as Client
  participant API as Order API
  participant DB as Database
  C->>API: Cancel order O
  API->>DB: Update O only if status = PENDING_PAYMENT
  DB-->>API: 1 row updated
  API-->>C: 200 CANCELLED
  Note over API,DB: Concurrent payment callback cannot blindly overwrite state
~~~

A common implementation uses a conditional update:

~~~sql
UPDATE orders
SET status = 'CANCELLED', updated_at = CURRENT_TIMESTAMP
WHERE id = :order_id
  AND status = 'PENDING_PAYMENT';
~~~

If the affected row count is zero, the order was missing or no longer in the expected state. The service then reads current state and returns a conflict or appropriate result. The transition and any associated durable event/outbox record should be committed atomically when required.

## 19. Consistency between API response and asynchronous work

An API that starts long-running work should not pretend the work is already complete.

For example:
- POST /exports returns 202 Accepted.
- The response includes an operation ID and a status URL.
- The client polls GET /operations/{id}, or receives a webhook/event when finished.

~~~mermaid
sequenceDiagram
  participant C as Client
  participant A as API
  participant Q as Queue
  participant W as Worker
  participant D as Database
  C->>A: POST /exports
  A->>D: Create operation = QUEUED
  A->>Q: Publish operation ID (reliably)
  A-->>C: 202 + operation URL
  Q->>W: Deliver job
  W->>D: Mark RUNNING then SUCCEEDED/FAILED
  C->>A: GET /operations/id
  A->>D: Read operation status
  A-->>C: Current status
~~~

The queue publish and database write create a dual-write problem. A transactional outbox is one common solution: write the operation and outbox event in one database transaction; a publisher later sends the event and marks it delivered. Consumers should be idempotent because delivery can repeat.

## 20. Authentication versus authorization

- **Authentication:** Who is making the request?
- **Authorization:** Is that caller allowed to perform this operation on this resource?

A valid access token does not imply permission to read every order. Authorization must include resource ownership, tenant boundaries, roles, scopes, and business state where relevant.

~~~mermaid
flowchart TD
  A["Incoming request"] --> B["Authenticate credential"]
  B --> C{"Credential valid?"}
  C -->|No| D["401"]
  C -->|Yes| E["Load target resource"]
  E --> F["Authorize caller against resource + action"]
  F --> G{"Allowed?"}
  G -->|No| H["403 or concealed 404"]
  G -->|Yes| I["Validate business state"]
  I --> J["Execute operation"]
~~~

Never rely on the client to hide buttons or avoid sending another user's identifier. Every server request must enforce authorization.

## 21. Idempotency implementation design

An idempotency record might contain:

| Field | Purpose |
|---|---|
| principal_id | Caller/account scope |
| operation | Endpoint or business action |
| key | Client-supplied idempotency key |
| request_hash | Detect same key with different payload |
| state | IN_PROGRESS / COMPLETED / FAILED |
| response_status | Original status code |
| response_body | Original safe response or reference |
| created_at / expires_at | Retention and cleanup |

Create a unique constraint over principal, operation, and key. Claim the key and create the business operation within a transaction or a carefully designed state protocol.

Important edge cases:
- Two duplicate requests arrive simultaneously.
- The first process crashes after claiming the key.
- The operation succeeds but the response cannot be persisted.
- A client reuses the key with a different body.
- A key expires while a client is still retrying.
- The downstream payment provider has its own idempotency behavior.

A simple in-memory map is not sufficient in a multi-instance production service.

## 22. API versioning and schema evolution in detail

### Additive evolution

Usually safer:
- Add an optional response field.
- Add a new resource or endpoint.
- Add an optional request field with a well-defined default.
- Add a new enum value only if clients are designed to tolerate unknown values.

Potentially breaking:
- Remove or rename a field.
- Change number to string or change units.
- Make an optional request field required.
- Change nullability.
- Change sorting or pagination semantics.
- Reinterpret a status value.

Even adding an enum value can break clients that use exhaustive switch statements. Treat enums as open sets unless clients can be guaranteed to update together.

### Deprecation process

1. Identify clients using the old behavior.
2. Publish a deprecation date and migration guide.
3. Add telemetry to observe usage.
4. Provide a replacement.
5. Notify known integrators.
6. Remove only after usage and support policy permit.

## 23. Contract-first development and OpenAPI

OpenAPI describes HTTP API paths, operations, parameters, request bodies, responses, and security requirements. It can drive documentation, client generation, mock servers, and contract validation.

A small OpenAPI fragment:

~~~yaml
openapi: 3.1.0
info:
  title: Orders API
  version: 1.0.0
paths:
  /v1/orders/{order_id}:
    get:
      summary: Get an order
      parameters:
        - name: order_id
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Order found
        "404":
          description: Order not found
~~~

A schema is only useful if it matches runtime behavior. Add tests that validate actual responses against the published contract.

## 24. GraphQL execution model and performance controls

GraphQL requests are parsed, validated against a schema, and executed through resolvers. A resolver fetches a field's value. Nested fields can cause a large number of backend calls if resolver execution is not planned.

### N+1 problem

A query asks for 100 users and each user's latest 5 posts. A naive implementation may execute:
- One query for 100 users.
- One query per user to load posts.
- Total: 101 queries.

Batching/data-loader patterns collect IDs and fetch related records in one query or a small number of batched queries.

Controls to consider:
- Maximum query depth.
- Complexity/cost scoring.
- Pagination required for collections.
- Request timeout and cancellation.
- Per-user rate limits.
- Field-level authorization.
- Resolver-level tracing.
- Persisted/allow-listed queries for sensitive workloads.

GraphQL does not remove backend complexity. It moves some response-shaping flexibility to the client and requires deliberate execution governance.

## 25. gRPC schema evolution and deadlines

Protocol Buffers use field numbers as stable wire identifiers. Never reuse a field number after deleting a field; reserve deleted numbers/names where appropriate. Add optional/new fields compatibly and follow protobuf's evolution rules.

gRPC calls should use deadlines. Without a deadline, a client can wait indefinitely for a stuck server. Propagate remaining deadline to downstream calls so a request does not outlive the caller's budget.

Use status codes intentionally:
- INVALID_ARGUMENT
- UNAUTHENTICATED
- PERMISSION_DENIED
- NOT_FOUND
- ALREADY_EXISTS
- FAILED_PRECONDITION
- RESOURCE_EXHAUSTED
- DEADLINE_EXCEEDED
- UNAVAILABLE
- INTERNAL

Do not translate every failure to INTERNAL; meaningful status semantics help clients decide whether to retry.

## 26. API observability

Measure:
- Request count by route/method/status.
- Latency percentiles, especially p95/p99.
- Error rate by stable error code.
- Timeout and retry count.
- Rate-limit rejections.
- Payload size.
- Dependency latency.
- Idempotency duplicate hits and conflicts.
- Client/app version distribution.

Avoid high-cardinality metric labels such as raw user IDs, order IDs, or arbitrary URLs. Put identifiers in structured logs/traces with access controls, not as metric dimensions.

Use a request/correlation ID across gateway, application, queue, and downstream services. Do not trust a client-provided ID blindly; validate length/format or generate a server-side ID.

## 27. Testing strategy for APIs

A robust API test suite includes:

1. **Unit tests:** Business rules and validation.
2. **Integration tests:** Database, queue, cache, and provider boundaries.
3. **Contract tests:** Request/response compatibility with consumers.
4. **Authorization tests:** Cross-user and cross-tenant access attempts.
5. **Concurrency tests:** Duplicate requests and competing state transitions.
6. **Load tests:** Throughput, latency, and saturation behavior.
7. **Fault tests:** Timeouts, duplicate messages, partial dependency failure.
8. **Compatibility tests:** Older supported clients and schema versions.

Test negative cases deliberately. Many severe API vulnerabilities are authorization failures rather than happy-path bugs.

## 28. Practical project: build a reliable order API

Extend the earlier FastAPI lab in this order:

**Milestone A — Domain and persistence**
- Define Customer, Product, Order, OrderItem, PaymentAttempt.
- Store orders in a relational database.
- Use transactions for order creation and state transitions.
- Snapshot product price/name into order items.

**Milestone B — Contract**
- Publish OpenAPI schema.
- Add cursor pagination to list orders.
- Use stable error codes.
- Include request IDs.
- Document all status codes.

**Milestone C — Security**
- Add authentication.
- Enforce ownership on every read/update.
- Add role/tenant checks.
- Validate every field and bound payload sizes.

**Milestone D — Reliability**
- Add idempotency-key persistence with a unique constraint.
- Add operation state for asynchronous payment processing.
- Use an outbox for durable event publication.
- Add bounded retries and deadlines.

**Milestone E — Testing and operations**
- Test duplicate concurrent order requests.
- Test cancel-versus-pay race.
- Test a lost response after commit.
- Add metrics, logs, traces, and dashboards.
- Load test pagination and order creation.

### Acceptance criteria

- Two simultaneous requests with the same key create one logical order.
- Reusing a key with a different payload returns a conflict.
- A user cannot read another user's order.
- Invalid state transitions are rejected.
- API errors contain stable codes and request IDs.
- Pagination does not return duplicate records under the documented ordering behavior.
- A worker can process a queued event more than once without duplicating the business effect.

## 29. Extended interview questions

**Q9. Why is an API contract more than an endpoint URL?**  
It includes method semantics, schemas, status codes, errors, authentication, authorization, pagination, versioning, rate limits, and operational expectations.

**Q10. How do you prevent an order from being both cancelled and paid?**  
Model allowed transitions explicitly and enforce them atomically, for example with conditional updates or optimistic concurrency. Payment callbacks must verify current state and reconcile races.

**Q11. How do you make an asynchronous API reliable?**  
Persist an operation record, return 202 with an operation resource, publish work through a durable mechanism such as an outbox, make consumers idempotent, and expose status.

**Q12. Why is a random ID not authorization?**  
An ID can be difficult to guess but can still leak through logs, URLs, screenshots, or other channels. The server must check whether the caller is allowed to access the resource.

**Q13. What is the GraphQL N+1 problem?**  
Nested field resolvers can issue one query per parent object. Batching and data-loader patterns aggregate related fetches.

**Q14. Why do gRPC clients need deadlines?**  
A deadline bounds how long a call can consume resources and lets downstream operations stop when the caller no longer needs the result.

**Q15. Why can adding an enum value be a breaking change?**  
Clients with exhaustive enum handling may fail when an unknown value arrives. Clients should be designed to tolerate future values where possible.

## 30. Additional assignments with worked answers

### Assignment 5 — Design an order status endpoint

**Worked answer:** Use GET /v1/orders/{id} for the order representation. If payment or fulfillment updates asynchronously, include explicit status and timestamps, but do not expose internal service states. Enforce ownership and document consistency delay. If clients need only status, a lightweight status subresource can reduce payload size.

### Assignment 6 — Prevent a cross-tenant data leak

**Worked answer:** Derive tenant identity from the authenticated principal, not from an untrusted request field. Every database query must be scoped to the authorized tenant. Add tests where tenant A attempts to access tenant B's object by changing the identifier. Apply the same checks to nested resources and exports.

### Assignment 7 — Handle a payment provider timeout

**Worked answer:** Mark the payment attempt as UNKNOWN/PENDING_RECONCILIATION rather than FAILED if the provider may have processed it. Query provider status using a stable provider reference or idempotency key. Do not create a new charge until the original outcome is known or a provider-supported idempotent retry is safe.

### Assignment 8 — Design a GraphQL query-cost policy

**Worked answer:** Assign a cost to fields, multiply collection costs by bounded page size, cap depth and total cost, require pagination for lists, and apply per-user budgets. Instrument actual resolver work because static query cost is an estimate, not a perfect predictor.

## 31. Mastery checklist

You should be able to translate use cases into resource models, identify invariants, design state transitions, choose pagination, create stable error formats, implement idempotency under concurrency, explain backward compatibility, secure object-level authorization, compare REST/GraphQL/gRPC, and outline an end-to-end reliable order API.

## 32. Further primary references

- Fielding dissertation — REST architectural style: https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm
- RFC 9110 — HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110
- RFC 9457 — Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457
- OpenAPI Specification: https://spec.openapis.org/oas/latest.html
- GraphQL specification: https://spec.graphql.org/
- gRPC documentation: https://grpc.io/docs/
- Protocol Buffers guides: https://protobuf.dev/programming-guides/
- OWASP API Security Top 10: https://owasp.org/www-project-api-security/
- Google API design guide: https://cloud.google.com/apis/design
