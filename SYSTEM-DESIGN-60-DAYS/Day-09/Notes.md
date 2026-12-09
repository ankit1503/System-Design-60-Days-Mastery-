# Day 09 — CDNs, Forward Proxies and Reverse Proxies

**Chapter standard:** standalone textbook chapter with first-principles explanation, practical system-design context, worked examples, interview questions, exercises and primary references.

## 1. Proxy mental model

A proxy is an intermediary that receives traffic and forwards it. A **forward proxy** acts on behalf of clients, commonly controlling outbound access. A **reverse proxy** sits in front of servers and receives inbound client traffic, then routes to backend services.

```mermaid
flowchart LR
 C[Client] --> F[Forward proxy] --> I[Internet destination]
 U[Internet user] --> R[Reverse proxy] --> A[Application servers]
```

Reverse proxies commonly terminate TLS, route requests, compress responses, enforce limits, cache content and hide backend topology. They are not automatically API gateways: an API gateway usually adds API-specific concerns such as authentication, quotas, request transformation and developer-facing policies.

## 2. CDN

A Content Delivery Network caches and serves content from edge locations closer to users. Static assets such as images, video segments, scripts and stylesheets are common candidates.

Typical flow:
1. Client requests an asset.
2. DNS/anycast/routing sends it to an edge point of presence.
3. Edge checks its cache.
4. On hit, edge returns the object.
5. On miss, edge fetches from origin, may cache it, then returns it.

## 3. Cache keys and cache control

A CDN cache key may include host, path and selected query/header values. If the key omits a representation-affecting dimension, users may receive the wrong variant. If it includes too many dimensions, hit ratio falls.

HTTP directives include:
- `Cache-Control: public` allows shared caches to store a response where other rules permit.
- `private` prevents shared caches from storing it.
- `max-age` defines freshness duration.
- `no-store` says not to store.
- `ETag` supports conditional revalidation.
- `Vary` indicates request headers that affect representation.

Do not cache personalized/private data at a shared edge unless the design explicitly and safely partitions it.

## 4. Origin shielding and invalidation

An origin shield is an additional cache layer that reduces repeated misses reaching the origin. Invalidation can use TTL expiry, purge APIs, versioned filenames or cache tags depending on the provider.

Versioned asset names such as `app.abc123.js` make immutable caching safer: new content receives a new URL. For rapidly changing data, use shorter TTLs or revalidation.

## 5. CDN capacity example

Assume a video service serves 100 TB/day and the CDN hit ratio by bytes is 95%. Approximate origin egress is 5 TB/day (ignoring metadata, retries and protocol overhead). A 95% request hit ratio is not necessarily 95% byte hit ratio; measure both.

## 6. Interview questions

1. Why use a CDN? Lower latency, reduced origin load and global content delivery.
2. What is cache poisoning? An attacker manipulates cache-key/request behavior so incorrect content is stored and served to other users.
3. What should not be cached publicly? Personalized/private responses, secrets and content whose authorization varies per user unless the cache key and policy safely isolate them.
4. CDN vs reverse proxy? A CDN is a distributed edge delivery/cache network; a reverse proxy is an intermediary in front of origin servers. A CDN often uses reverse proxies at edge.
5. How invalidate content? TTL, purge, versioned URLs, cache tags and revalidation.

## 7. Assignment with solution

A user-specific profile endpoint is accidentally cached at a shared CDN. What is the fix?

**Solution:** set appropriate private/no-store cache policy, ensure authorization is enforced at origin, purge contaminated cache entries, and review cache keys and CDN rules. Do not assume cookies automatically partition cache safely.

## Further reading
- [Cloudflare CDN learning center](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)
- [MDN HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- [RFC 9111 — HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)

## Self-check
- [ ] I can distinguish forward proxy, reverse proxy and CDN.
- [ ] I can explain cache key, TTL, ETag and invalidation.
- [ ] I can identify risks of caching private data.


---

## Advanced chapter: proxies and CDNs in production

### 1. Forward proxy versus reverse proxy

~~~mermaid
flowchart LR
  subgraph ClientSide["Forward proxy"]
    U["User device"] --> F["Forward proxy"] --> W["Internet service"]
  end
  subgraph ServerSide["Reverse proxy"]
    C["Internet client"] --> R["Reverse proxy"] --> O["Origin application"]
  end
~~~

A forward proxy acts on behalf of clients, often for egress control, filtering, privacy, or caching. A reverse proxy acts on behalf of servers, hiding origin topology and providing TLS termination, routing, caching, compression, and protection.

### 2. CDN request path

~~~mermaid
sequenceDiagram
  participant U as User
  participant D as DNS / CDN edge
  participant E as Edge cache
  participant O as Origin
  U->>D: Resolve static.example.com
  D-->>U: Nearby edge address
  U->>E: GET /assets/app.js
  alt Cache hit
    E-->>U: Cached object
  else Cache miss
    E->>O: Fetch object
    O-->>E: Object + cache headers
    E-->>U: Object
  end
~~~

A CDN is a geographically distributed delivery system. It can cache static objects, terminate TLS, route traffic, absorb traffic spikes, and apply edge security policies. The edge location is not necessarily the physically nearest location; routing and provider topology determine selection.

### 3. Cache keys and cache correctness

A cache key commonly includes scheme, host, path, and selected query/header dimensions. If the response varies by language, device, authorization, or cookie, the cache policy must account for that variation. A missing cache-key dimension can leak one user's response to another.

Use:
- Content-hashed URLs for immutable static assets.
- Short freshness plus validators for frequently updated public data.
- Private/no-store behavior for sensitive personalized data.
- Explicit query parameter normalization.
- Purge/versioning strategy for invalidation.

### 4. Cache hierarchy

~~~mermaid
flowchart TD
  B["Browser cache"] --> E["CDN edge cache"]
  E --> S["Regional shield cache"]
  S --> R["Reverse proxy cache"]
  R --> O["Origin application"]
  O --> DB["Database / object store"]
~~~

A shield cache can reduce duplicate origin fetches from many edge locations. Cache stampede protection, request coalescing, stale-while-revalidate, and origin rate limits help protect the origin during expiry spikes.

### 5. Proxy headers and trust

Headers such as Forwarded and X-Forwarded-For can carry original client information. They are trustworthy only when inserted or sanitized by a trusted proxy. If an application accepts arbitrary client-supplied forwarded headers, attackers may spoof client IPs and bypass IP-based controls.

Define exactly which proxy hops are trusted. Log both the direct peer address and the validated client address when appropriate.

### 6. TLS and origin protection

TLS may terminate at the CDN/reverse proxy. Secure the edge-to-origin path with TLS, and consider mutual TLS or origin authentication so attackers cannot bypass the CDN and contact the origin directly. Restrict origin ingress to trusted edge networks where feasible.

### 7. Failure modes

- Cache poisoning from incorrect cache keys.
- Stale content after a deployment.
- Origin overload after mass cache expiry.
- Large uploads rejected by proxy body-size limits.
- WebSocket disconnects from short idle timeouts.
- Redirect loops from incorrect scheme/forwarded-proto handling.
- Client IP spoofing from untrusted forwarded headers.

### 8. Interview questions and solved exercise

**Why use a reverse proxy?** Centralizes TLS, routing, compression, caching, request limits, and origin protection without embedding these concerns in every application.

**How can a CDN reduce origin load?** Cache reusable responses at edge locations, coalesce simultaneous misses, and serve stale content when policy permits.

**Design a global static asset service:** Put versioned assets in object storage, publish through a CDN, use content-hashed paths and long immutable TTLs, enable compression, protect origin access, and monitor hit ratio, origin fetch rate, 4xx/5xx, and edge latency.
