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
