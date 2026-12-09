# Day 01 — System Design from First Principles

**Time:** 2–3 hours | **Level:** Beginner → Intermediate  
**Outcome:** Explain system design, separate requirements, ask useful questions, draw an architecture and implement a tiny URL shortener.

## 1. Intuition
Imagine a URL shortener. A user submits a long URL and receives a short link. Another person opens it and reaches the original page. The obvious work is saving and looking up a mapping. Real design questions include: how many users, how many redirects per second, what if two requests generate the same code, what if the database is down, how fast must redirects be, can links expire, and how do we block malicious URLs?

System design is deciding how software components, data, networks and operational processes cooperate to satisfy requirements under constraints.

## 2. What is a system?
A system is a set of cooperating components:
- Client: browser/mobile application.
- DNS/network/TLS: locate and securely reach the service.
- CDN/load balancer: route requests.
- API gateway/application service: authenticate and execute business logic.
- Database/cache/object storage: persist and retrieve data.
- Queue/workers: process asynchronous work.
- Monitoring/deployment/security: operate the product safely.

A design is more than boxes. Each box needs a responsibility, each arrow represents data/control flow, and each important failure needs a response.

## 3. Functional requirements
These describe what the product does. Version one:
1. Create a short code for a valid URL.
2. Redirect a code to its destination.
3. Reject invalid or disallowed URLs.
4. Optionally expire links.

Custom aliases and analytics can be later features. Confirm scope instead of assuming every feature is required.

## 4. Non-functional requirements
These describe how well it works.

| Property | Meaning | Example |
|---|---|---|
| Latency | Time for one operation | Redirect should be fast |
| Throughput | Work completed per second | Handle peak redirects |
| Availability | Fraction of time requests succeed | Redirect remains usable |
| Durability | Acknowledged data survives failures | Created links are not lost |
| Consistency | Values readers are allowed to observe | New link resolves predictably |
| Scalability | Handle workload growth | Add capacity |
| Security | Protect users and system | Block abuse/unauthorized edits |
| Cost | Infrastructure and operations expense | Avoid overbuilding |
| Operability | Deploy/debug/recover | Metrics, alerts, runbooks |

Properties can conflict. Waiting for replicas can improve durability but add latency. Serving cached values can improve speed but temporarily show stale data.

## 5. Clarify before drawing
Ask:
- Is the service public or internal?
- Are custom aliases required?
- Can owners update/delete links?
- Do links expire?
- Is analytics in scope?
- What is the read/write ratio?
- What latency and availability targets matter?
- Is multi-region operation required?

If numbers are unavailable, state assumptions clearly.

## 6. First requirements document
**Functional:** create link, redirect, validate URL, support expiry if in scope.  
**Non-functional:** read-heavy path, low redirect latency, durable mapping, tolerate an application-instance failure, abuse prevention.  
**Out of scope for v1:** advanced analytics, custom domains, billing, active-active multi-region writes.

A small correct design is better than an enormous unfinished design.

## 7. First architecture
```mermaid
flowchart LR
  U[Browser / Mobile] --> DNS[DNS]
  DNS --> LB[Load Balancer]
  LB --> API[URL Service]
  API --> DB[(Mapping Database)]
  API --> C[(Optional Cache)]
```

The client resolves the domain, reaches the load balancer and is routed to a healthy service. The service checks cache/database and returns a redirect. Cache is optional until workload justifies it.

## 8. Request flows

### Create
```mermaid
sequenceDiagram
  participant C as Client
  participant A as URL API
  participant D as Database
  C->>A: POST /v1/links
  A->>A: Validate URL and policy
  A->>A: Generate code
  A->>D: Insert code → destination
  D-->>A: Commit
  A-->>C: 201 Created + short URL
```

A unique database constraint is essential. Two service instances can race: both check a code is unused. The database must reject one duplicate. The service can generate another code and retry a bounded number of times.

### Redirect
```mermaid
sequenceDiagram
  participant C as Browser
  participant A as URL API
  participant K as Cache
  participant D as Database
  C->>A: GET /abc123
  A->>K: Lookup code
  alt Cache hit
    K-->>A: Destination
  else Cache miss
    A->>D: Lookup code
    D-->>A: Destination
    A->>K: Populate cache with TTL
  end
  A-->>C: HTTP redirect
```

301 redirects may be cached aggressively by browsers/intermediaries; 302 is more temporary. Choose based on whether destinations can change and desired caching behaviour.

## 9. Essential vocabulary
- Client/server: requester and request handler.
- Endpoint: network-accessible API operation.
- Load balancer: distributes requests across healthy instances.
- Database: durable source of truth for structured records.
- Cache: faster copy that can become stale.
- Queue: buffer between producers and consumers.
- Synchronous: caller waits for result.
- Asynchronous: accepted work completes later.
- Horizontal scaling: add instances/machines.
- Vertical scaling: increase one machine's resources.
- Bottleneck: resource limiting total capacity.
- Failure domain: components affected by one failure.

## 10. Build a tiny URL shortener (Python + SQLite)
This teaches validation, uniqueness and persistence. It is a local single-node exercise, not a scalable production design.

```python
import sqlite3
import secrets
import string
from urllib.parse import urlparse

DB = "shortener.db"
ALPHABET = string.ascii_letters + string.digits

def connect():
    return sqlite3.connect(DB)

def initialize():
    with connect() as db:
        db.execute("""
            CREATE TABLE IF NOT EXISTS links (
                code TEXT PRIMARY KEY,
                destination TEXT NOT NULL,
                created_at TEXT DEFAULT CURRENT_TIMESTAMP
            )
        """)

def valid_url(value: str) -> bool:
    parsed = urlparse(value)
    return parsed.scheme in {"http", "https"} and bool(parsed.netloc)

def make_code(length=7):
    return "".join(secrets.choice(ALPHABET) for _ in range(length))

def shorten(destination: str) -> str:
    if not valid_url(destination):
        raise ValueError("Only valid http/https URLs are accepted")
    for _ in range(5):
        code = make_code()
        try:
            with connect() as db:
                db.execute(
                    "INSERT INTO links(code, destination) VALUES (?, ?)",
                    (code, destination),
                )
            return code
        except sqlite3.IntegrityError:
            # Unique-key collision: try a different code.
            continue
    raise RuntimeError("Could not allocate a unique short code")

def resolve(code: str):
    with connect() as db:
        row = db.execute(
            "SELECT destination FROM links WHERE code = ?", (code,)
        ).fetchone()
    return row[0] if row else None

if __name__ == "__main__":
    initialize()
    code = shorten("https://example.com/a/long/path")
    print(code, resolve(code))
```

### Understand the code
- SQLite persists the mapping locally.
- The primary key prevents duplicate codes at commit time.
- secrets generates unpredictable tokens; it does not solve every abuse/security problem.
- Parameterized SQL separates user input from SQL syntax.
- The retry loop handles collisions; the database is still the authority.
- This is single-node: no distributed ID allocation, rate limiting, multi-region or high availability.

### Run and extend
1. Save as shortener.py and run python shortener.py.
2. Run twice; observe different codes.
3. Try ftp://example.com; inspect validation error.
4. Add a delete function.
5. Add expires_at and reject expired links.
6. Test invalid URL, unknown code and a forced collision by mocking make_code.

## 11. Worked interview opening
"I'll scope link creation and redirection first, estimate read/write load, define APIs and data, draw a basic architecture, then deep-dive code generation and redirect performance. I'll assume public links, optional expiry, and redirects much more frequent than creation unless you prefer different assumptions."

Then discuss:
- APIs: POST /v1/links and GET /{code}.
- Data: code primary key, destination, created_at, expires_at, owner_id.
- Architecture: stateless API service, durable mapping store, optional cache.
- Deep dives: collision handling, cache TTL/invalidation, abuse prevention.
- Reliability: replication/backups, health checks, timeouts, rate limits, observability.
- Trade-off: begin with relational DB; shard only after measured need.

## 12. Common mistakes
1. Adding Kafka, Redis and Kubernetes before understanding workload.
2. Saying "high availability" without specifying tolerated failures.
3. Ignoring uniqueness and concurrent writes.
4. Treating cache as source of truth.
5. Retrying non-idempotent writes blindly.
6. Giving QPS without calculation/units.
7. Ignoring abuse, privacy and operating cost.
8. Describing only the happy path.

## 13. Assignments with answer guidance
**A. Classify requirements**
- "User can create a link" — functional.
- "Redirect p95 below 100 ms" — non-functional latency target.
- "Created links survive a database-node failure" — durability/availability.
- "Only owner can delete a link" — authorization behaviour and security constraint.

**B. Why is the primary key important?**  
It enforces uniqueness during concurrent requests. Application check-then-insert can race; the database uniqueness constraint is the final correctness boundary.

**C. Why add a cache?**  
If redirect reads are frequent and database is a measured bottleneck, cache hot mappings. Define TTL, invalidation, memory limits and cache-outage behaviour.

**D. Why not start with microservices?**  
The initial domain is small. A modular service avoids unnecessary network boundaries and distributed transactions. Split when independent scaling, ownership, deployment or fault isolation justifies it.

**E. What if the database is unavailable?**  
Cached redirects may continue temporarily if policy permits; cache misses cannot resolve. Return a controlled error, use bounded timeouts/retries, alert and restore DB. Never invent a destination or claim success.

## 14. Interview questions and answers
1. **What is system design?** Reasoning about components, data, interactions and constraints.
2. **Functional vs non-functional?** Behaviour vs quality/operational constraints.
3. **Scalability?** Handling increased workload while meeting defined targets.
4. **Vertical vs horizontal scaling?** Bigger machine vs more machines.
5. **Bottleneck?** Constrained resource limiting throughput/latency.
6. **Why load balancer?** Distributes traffic and routes around unhealthy instances.
7. **Cache?** Faster copy reducing origin work, with staleness/invalidation concerns.
8. **Queue?** Buffer decoupling producer and consumer timing.
9. **Why DB uniqueness constraint?** Protects correctness under concurrent writes.
10. **Idempotency?** Repeating an operation has the same intended effect as doing it once.
11. **p99 latency?** 99% of measured requests complete at or below that duration.
12. **Failure domain?** Scope impacted by one failure.
13. **Eventual consistency?** Replicas may temporarily disagree but converge under stated assumptions.
14. **Why avoid premature microservices?** They add distributed failure and operational complexity.
15. **Production-ready design?** Correctness, security, reliability, observability, deployment and recovery.

## 15. Self-check
Continue when you can explain system design; distinguish requirement types; ask five useful questions; draw and narrate the architecture; run/modify the code; and explain three failure cases.

**Next:** Day 02 — latency, throughput, concurrency, availability and durability.
