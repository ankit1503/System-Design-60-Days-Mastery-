# Day 10 — Load Balancing and Service Discovery

**Chapter standard:** standalone textbook chapter with first-principles explanation, practical system-design context, worked examples, interview questions, exercises and primary references.

## 1. Why load balancing exists

A load balancer distributes requests or connections across multiple backend instances. It improves utilization, supports horizontal scaling and can remove unhealthy instances from service. It does not create backend capacity and cannot fix a saturated database by itself.

## 2. Layer 4 vs Layer 7

- **L4 load balancing** routes based on transport/network information such as IP address, protocol and port. It generally does not need to understand HTTP paths or application headers.
- **L7 load balancing** understands application protocols such as HTTP and can route by host, path, header, cookie or other request properties. It can terminate TLS and apply richer policies.

L7 provides more routing intelligence but requires protocol awareness and can consume more resources. Choose based on routing requirements and performance/security boundaries.

## 3. Common algorithms

- **Round robin:** send each new request to the next backend in order. Simple, but assumes similar capacity and request cost.
- **Weighted round robin:** assign more traffic to larger/healthier instances.
- **Least connections:** choose the backend with fewest active connections. Useful when connection durations vary, but active connection count is not always equal to work.
- **Least response time:** prefer fast backends; beware feedback loops and noisy measurements.
- **Random / power of two choices:** random selection, sometimes comparing two candidates to avoid centralized state.
- **Consistent hashing:** map keys and nodes onto a hash ring so adding/removing nodes remaps a smaller portion of keys. Useful for cache affinity/partition routing, not a universal request balancing algorithm.

## 4. Health checks and draining

A health check should test whether an instance can serve traffic, not merely whether its process exists. Readiness indicates whether it should receive new traffic; liveness indicates whether it should be restarted. During deploy/scale-in, connection draining allows in-flight requests to finish before termination.

## 5. Service discovery

In dynamic environments, instances appear and disappear. Service discovery maps a logical service name to healthy endpoints.

Approaches:
- DNS-based discovery;
- central registry (e.g. Consul, etcd, ZooKeeper concepts);
- platform-native discovery (e.g. Kubernetes Services);
- client-side discovery, where clients select from registry results;
- server-side discovery, where a load balancer selects the endpoint.

Discovery data can be stale. Clients need timeouts, retries, health checking and safe behavior when endpoints change.

## 6. Architecture

```mermaid
flowchart LR
 C[Clients] --> LB[Load balancer]
 LB --> A[Instance A]
 LB --> B[Instance B]
 LB --> D[Instance C]
 R[Service registry] --> LB
 A --> R
 B --> R
 D --> R
```

## 7. Interview questions

1. L4 vs L7? L4 uses transport/network metadata; L7 understands application requests and can route by HTTP semantics.
2. Why is round robin not always fair? Requests may have different costs and instances may have different capacity.
3. When use least connections? When connection duration correlates with load.
4. What does consistent hashing solve? Reduces key remapping when membership changes.
5. Why health check and readiness differ? A process may be alive but not ready to serve new traffic.
6. What is connection draining? Stop assigning new work while allowing active connections to complete.

## 8. Assignment and answer

Three backends have capacities 1x, 2x and 3x. How would weighted round robin distribute 600 equal-cost requests?

**Answer:** weights 1:2:3, total 6. Assign approximately 100, 200 and 300 requests respectively. Real workloads need observed capacity and health, not just static weights.

## Further reading
- [Google Cloud Load Balancing overview](https://cloud.google.com/load-balancing/docs/load-balancing-overview)
- [Kubernetes Services and networking](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Consistent hashing overview](https://en.wikipedia.org/wiki/Consistent_hashing)

## Self-check
- [ ] I can compare L4 and L7.
- [ ] I can select a balancing algorithm based on workload.
- [ ] I can explain health checks, draining and service discovery.
