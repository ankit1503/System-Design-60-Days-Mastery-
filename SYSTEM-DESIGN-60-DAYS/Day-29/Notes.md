# Day 29 — Monoliths, Modular Monoliths and Microservices

**Learning outcome:** Explain the architecture pattern, its guarantees, trade-offs, operational risks and interview use cases.

## 1. Monolith

A monolith is deployed as one application unit. It can contain modules with clear internal boundaries. A monolith is not automatically poorly designed; a modular monolith can provide strong boundaries without distributed operations.

Advantages: simple local calls, easier transactions, fewer network failure modes and simpler deployment. Risks: modules become coupled, releases affect the whole app and scaling may be coarse-grained.

## 2. Microservices

Microservices are independently deployable services organized around business capabilities and data ownership. They communicate over network protocols and own their data.

Benefits: independent deployment, scaling and team ownership. Costs: network latency, partial failure, distributed transactions, observability, versioning, security and operational overhead.

## 3. Service boundaries

Choose boundaries based on:
- business capability/domain language;
- data ownership and invariants;
- independent scaling/release needs;
- team ownership;
- change coupling;
- acceptable latency and failure boundaries.

Avoid splitting by technical layer (one service for controllers, one for DB access) if that creates chatty distributed calls.

## 4. Distributed monolith warning

If services must be deployed together, share one database schema, make synchronous calls in long chains and cannot operate independently, the system may have microservice deployment complexity without the benefits.

## 5. Migration approach

Start with a modular monolith, observe module boundaries, extract a service only when there is a clear reason, define API/event contracts, migrate data ownership carefully, and use strangler routing to move traffic gradually.

## 6. Interview questions

1. When use a monolith? Small teams, early products, strong transaction needs and low operational capacity.
2. When microservices? Independent scale/release/ownership and mature platform/operations.
3. Why database per service? Clear ownership and independent evolution; not necessarily one physical DB server per service.
4. What is a strangler pattern? Gradually route functionality from legacy system to replacement.
5. What is a distributed monolith? Services tightly coupled through runtime/deployment/data dependencies.

## 7. Exercise and answer

A startup with 4 engineers wants 20 microservices. **Answer:** start with a modular monolith unless independent scale or ownership requirements justify separation. Keep modules testable and data boundaries explicit to enable future extraction.

## Further reading
- [Martin Fowler — Monolith First](https://martinfowler.com/bliki/MonolithFirst.html)
- [Microsoft microservices architecture](https://learn.microsoft.com/azure/architecture/guide/architecture-styles/microservices)
