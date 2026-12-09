# Day 10 — Load Balancers, Traffic Distribution and Consistent Hashing

> **How to study this chapter:** Do not jump to the algorithms. First understand every building block and the problem it solves. Then compare the techniques, walk through examples, and finally see how they fit into a real architecture.

## 1. The problem: one server is not enough

Imagine you build an online shopping website. At the beginning, one backend server handles every request:
- Show products.
- Log in users.
- Add items to carts.
- Place orders.

At first, this is fine. But after a big sale, thousands of people visit at the same time. The server may become overloaded. Pages become slow, requests wait, and some users see errors.

One solution is to run multiple copies of the same backend application.

~~~mermaid
flowchart TD
  U["Many users"] --> S1["Backend server 1"]
  U --> S2["Backend server 2"]
  U --> S3["Backend server 3"]
~~~

But now we have a new question:

**How do users know which server to contact? Who decides where each request should go?**

This is the problem solved by a load balancer.

## 2. First concept: what is a server or backend instance?

In this chapter, a **backend server** or **backend instance** means one running copy of your application.

For example, suppose you deploy the same shopping application on three machines:

- Server A: application version 1.
- Server B: application version 1.
- Server C: application version 1.

All three can handle the same kind of request. They are three instances of one service.

A server has limited resources:
- CPU performs calculations.
- RAM holds data the application is currently using.
- Network capacity sends and receives data.
- Worker threads or processes handle incoming requests.

If too many requests arrive, a server can become overloaded.

## 3. First concept: what is a load balancer?

A **load balancer** is a component that receives incoming network traffic and chooses which backend instance should handle it.

Think of a busy toll plaza:
- Cars arrive at one entrance.
- A traffic controller directs each car to a suitable open toll booth.
- If one booth is closed, cars are sent to other booths.

A load balancer does a similar job for requests.

~~~mermaid
flowchart TD
  U1["User 1"] --> LB["Load balancer"]
  U2["User 2"] --> LB
  U3["User 3"] --> LB
  LB --> A["Backend A"]
  LB --> B["Backend B"]
  LB --> C["Backend C"]
~~~

### What exactly does it do?

A load balancer commonly performs these jobs:

1. **Receives traffic:** Users connect to the load balancer's address.
2. **Chooses a backend:** It uses a rule called a load-balancing algorithm.
3. **Forwards the request:** It sends the request to the selected server.
4. **Checks server health:** It avoids sending new traffic to servers that cannot serve requests.
5. **Handles connection behavior:** Depending on its type, it may create, reuse, or forward network connections.
6. **May provide extra features:** TLS termination, routing by URL path, access rules, logging, and traffic limits.

### What does it NOT do?

A load balancer does not magically make the application faster. It does not fix a slow database query. It does not create unlimited capacity. It distributes work across the capacity you already have.

If all backend servers wait on one overloaded database, adding more backend servers may make database overload worse.

## 4. Understand the request path

Suppose the user opens \`shop.example.com/products\`.

1. DNS points the website name to the load balancer's public address.
2. The browser connects to the load balancer.
3. The load balancer chooses one healthy backend.
4. The backend reads product information and creates a response.
5. The response travels back to the user.

~~~mermaid
sequenceDiagram
  participant U as User browser
  participant DNS as DNS
  participant LB as Load balancer
  participant A as Backend A
  participant DB as Database
  U->>DNS: Find shop.example.com
  DNS-->>U: Load balancer address
  U->>LB: GET /products
  LB->>A: Forward request
  A->>DB: Read products
  DB-->>A: Product data
  A-->>LB: HTTP response
  LB-->>U: HTTP response
~~~

The user generally does not need to know which backend server handled the request.

## 5. Important vocabulary before learning algorithms

| Term | Meaning in simple English |
|---|---|
| Client | The application making a request, such as a browser or phone |
| Backend / server instance | One running copy of the application |
| Load balancer (LB) | The traffic director in front of backend servers |
| Backend pool | The group of servers that can receive traffic |
| Listener | The address and port where the load balancer accepts connections |
| Target | A backend server that can receive forwarded traffic |
| Health check | A test to decide whether a server can receive traffic |
| Connection | A communication channel between two endpoints |
| Request | One operation asked for by a client |
| Session | Information about a user's interaction over time |
| Sticky session | A rule that tries to send the same client to the same backend |
| Failover | Moving work away from a failed component |
| Draining | Stop sending new work to a server but let existing work finish |

These words appear often in system design discussions. Understand them before comparing techniques.

## 6. Two major types: Layer 4 and Layer 7 load balancing

To understand these types, remember that network communication is organized into layers. For this chapter, you only need this simple distinction:

- Layer 4 deals with transport connections, such as TCP or UDP.
- Layer 7 deals with application messages, such as HTTP requests.

### 6.1 Layer 4 load balancer

A Layer 4 (L4) load balancer makes routing decisions using information such as:
- Source and destination IP address.
- Source and destination port.
- Transport protocol, such as TCP or UDP.

It generally does not need to understand the HTTP URL or JSON body.

Example:
- A request reaches the load balancer at IP 203.0.113.10, port 443.
- The L4 balancer chooses Backend B.
- It forwards the connection traffic to Backend B.

**Think of L4 as directing traffic based on the destination building and entrance, not reading the form inside the envelope.**

Good fit:
- High-volume TCP/UDP traffic.
- When routing does not need URL or HTTP-header information.
- When low processing overhead is important.

### 6.2 Layer 7 load balancer

A Layer 7 (L7) load balancer understands the application protocol, commonly HTTP.

It can inspect information such as:
- Host name: \`api.example.com\`.
- Path: \`/payments\` or \`/images\`.
- HTTP method: GET or POST.
- Headers and cookies.
- Sometimes other request properties.

Example routing rules:
- \`/images/*\` goes to image servers.
- \`/payments/*\` goes to payment service.
- \`/products/*\` goes to product service.

**Think of L7 as opening the envelope, reading which department should handle it, and then forwarding it.**

Good fit:
- Routing based on URL path or hostname.
- HTTP-aware features.
- TLS termination and HTTP-level policies.

~~~mermaid
flowchart TD
  U["Incoming request"] --> LB["Load balancer"]
  LB --> Q{"Which information is used?"}
  Q -->|"IP, port, TCP/UDP"| L4["Layer 4 decision"]
  Q -->|"Host, path, headers"| L7["Layer 7 decision"]
  L4 --> A["Selected backend"]
  L7 --> B["Selected application/service"]
~~~

### L4 versus L7 comparison

| Question | Layer 4 | Layer 7 |
|---|---|---|
| Understands TCP/UDP? | Yes | Yes, when used over them |
| Understands HTTP path? | No, generally | Yes |
| Can route by hostname/path? | No, generally | Yes |
| Can inspect HTTP headers? | No, generally | Yes |
| Processing work | Usually lower | Usually higher |
| Example use | Forward TCP traffic | Route \`/api\` and \`/images\` differently |

Neither is always better. Choose based on what information your routing decision needs.

## 7. What is a load-balancing algorithm?

An **algorithm** is simply a set of rules used to make a decision.

A load-balancing algorithm decides which backend receives the next request or connection.

Imagine three servers: A, B and C. The algorithm is the rule that chooses one of them.

Let's understand the common algorithms one by one.

## 8. Technique 1: Round robin

**Meaning:** Give the next request to the next server in a repeating order.

Imagine three checkout counters. Customers are sent to A, then B, then C, then back to A.

~~~mermaid
flowchart LR
  R1["Request 1"] --> A["Server A"]
  R2["Request 2"] --> B["Server B"]
  R3["Request 3"] --> C["Server C"]
  R4["Request 4"] --> A
  R5["Request 5"] --> B
~~~

Sequence:
- Request 1 → A
- Request 2 → B
- Request 3 → C
- Request 4 → A
- Request 5 → B
- Request 6 → C

**When is it useful?**
- Servers have similar capacity.
- Requests take roughly similar time.
- A simple distribution rule is sufficient.

**What is the problem?**

Suppose Server A is powerful and can handle 1,000 requests, but Server B is small and can handle only 200. Giving them equal traffic may overload B.

Also, one request may take 5 milliseconds while another takes 10 seconds. Round robin does not understand the cost of a request.

## 9. Technique 2: Weighted round robin

**Meaning:** Give more requests to servers that can handle more work.

Each server gets a weight. A higher weight means it receives a larger share of traffic.

Example:

| Server | Weight | Approximate share |
|---|---:|---:|
| A | 5 | 50% |
| B | 3 | 30% |
| C | 2 | 20% |
| Total | 10 | 100% |

For 100 similar requests, a rough target is:
- A receives 50.
- B receives 30.
- C receives 20.

**When is it useful?**
- Servers have different CPU/memory capacity.
- Some servers are larger machines.
- You are gradually moving traffic to a new version.

**Limitation:** A weight is not a perfect measurement of real-time load. If request costs vary widely, weighted round robin can still overload a server.

## 10. Technique 3: Least connections

First understand **active connection**.

A connection is a communication channel between a client and a server. Some connections finish quickly. Others stay open for a long time.

Least connections chooses the server with the fewest currently active connections.

Example:

| Server | Active connections |
|---|---:|
| A | 40 |
| B | 12 |
| C | 25 |

The next connection is sent to B.

**Why can this be better than round robin?**

Imagine Server A has 40 users downloading large files and Server B has 12 users making small requests. Sending the next connection to B may be a sensible choice.

**Limitation:** One connection does not always equal one unit of work. A server may have fewer connections but be doing expensive CPU work. The algorithm also needs reasonably current connection counts.

## 11. Technique 4: Weighted least connections

This combines two ideas:
- Servers have different capacities.
- Servers have different active connection counts.

A powerful server may be allowed more active connections than a small server.

The balancer considers both the server's weight and its current connections. Exact formulas vary by implementation.

Use it when server capacity differs and connection count is a useful signal of load.

## 12. Technique 5: Least response time

**Meaning:** Prefer a server that is currently responding quickly, sometimes also considering its active connections.

Example:
- Server A average recent response time: 80 ms.
- Server B: 300 ms.
- Server C: 120 ms.

The algorithm may prefer A.

**Why is it useful?** Response time can reveal that a server or its dependencies are becoming slow.

**What can go wrong?**
- A short measurement window can be noisy.
- A server may receive more traffic because it was fast a moment ago, then become overloaded.
- Slow requests may be caused by a shared database, not the server itself.

Good implementations smooth measurements and avoid reacting too aggressively.

## 13. Technique 6: Random choice and Power of Two Choices

### Random choice

Pick a backend at random.

This is simple and can distribute many requests reasonably well over time.

### Power of Two Choices

Instead of checking every server, randomly choose two servers and send the request to the one that appears less busy.

Example:
1. Randomly pick A and C.
2. A has 20 active requests; C has 8.
3. Choose C.

Why is this interesting? Checking every server can require shared state and coordination. Comparing only two candidates is much cheaper and can still produce a good distribution.

Use it when you want a scalable selection method without a central component tracking every detail.

## 14. Technique 7: IP hash and sticky sessions

First understand the problem of a session.

Imagine a user logs in. The application stores that user's temporary session data on Server A. The next request goes to Server B. Server B does not have that session data, so the user may appear logged out.

One workaround is **sticky sessions**: try to send requests from the same user to the same backend.

An IP-hash approach uses the client's IP address as an input to a hash function and maps the result to a backend.

Simplified example:

~~~python
server_index = hash(client_ip) % number_of_servers
~~~

The same IP tends to select the same server while the server pool stays unchanged.

**Problems:**
- Many users may share one public IP (for example, office or mobile carrier NAT).
- A user may change networks and get a different IP.
- Adding or removing servers can change mappings.
- If one server fails, session behavior needs a recovery plan.

**Better general design:** Keep important session data in shared storage or use a carefully designed secure token. Then any healthy backend can handle the request. Sticky sessions may still be useful for special cases, but should not be used to hide a state-management problem.

## 15. Technique 8: Consistent hashing — understand the problem first

This is a very important concept. Do not memorize the phrase without understanding why it exists.

### 15.1 First: what is hashing?

A hash function takes an input and produces a number.

For example:
- Input: \`user-123\`
- Hash function: a chosen hash algorithm
- Output: a number such as \`84721\`

The same input and same hash function produce the same output.

Hashing is useful because we can turn a name or key into a number that helps us choose a server.

### 15.2 The simple modulo method

Suppose we have 3 cache servers: A, B and C.

A simple way to choose a server is:

~~~python
server_index = hash(key) % number_of_servers
~~~

The percent sign here means remainder (modulo).

For a small example, suppose the hash of a key is 17.

- 17 % 3 = 2, so choose server index 2.
- With indexes 0, 1, 2, this means the third server.

This works while the number of servers stays the same.

### 15.3 The problem when a server is added

Suppose we add Server D. Now there are 4 servers.

- 17 % 4 = 1, so the same key now goes to server index 1.

The key moved to a different server even though its own value did not change.

This happens to many keys when the number of servers changes. The cache may suddenly lose many useful stored copies. Requests go to the database instead, causing a large increase in database traffic. This is called a **cache miss storm**.

~~~mermaid
flowchart TD
  A["3 servers: A, B, C"] --> B["key hashes to index 2"]
  B --> C["Key stored on C"]
  D["Add server D"] --> E["Now 4 servers"]
  E --> F["Same key hashes to index 1"]
  F --> G["Key now points to B"]
  G --> H["Old cache copy on C is not found"]
~~~

The main problem is not that modulo is mathematically wrong. The problem is that changing the server count changes the result for many keys.

### 15.4 What is consistent hashing?

**Consistent hashing is a way to assign keys to servers so that when servers are added or removed, only a smaller portion of keys usually need to move.**

It is useful for:
- Distributing cache keys across cache servers.
- Partitioning data across storage nodes.
- Routing requests for a particular key to a predictable node.

### 15.5 Understand the hash ring

Imagine all possible hash values arranged around a circle. This circle is called a **hash ring**.

Both servers and data keys are converted into positions on the same ring.

Steps:
1. Hash each server name to get its position on the ring.
2. Hash each data key to get its position on the ring.
3. Starting at the key's position, move clockwise.
4. The first server encountered owns that key.

~~~mermaid
flowchart TD
  A["Hash server names"] --> B["Place servers on ring"]
  C["Hash a data key"] --> D["Place key on same ring"]
  B --> E["Move clockwise from key"]
  D --> E
  E --> F["First server found owns key"]
~~~

Think of the ring as a circular road. A key is a house on that road. The first server location clockwise from the house is responsible for it.

### 15.6 Example: add one server

Suppose the ring has three server positions: A, B and C.

A key is assigned to the first server clockwise from its position.

Now add server D between A and B.

Only the keys in the section that now belongs to D need to move to D. Keys in other sections continue to belong to their previous servers.

That is the key benefit: adding a server does not require moving every key.

### 15.7 What are virtual nodes?

With only one position per server, the ring may be uneven. One server might receive a very large section of the ring, while another receives a tiny section.

A **virtual node** is an additional position on the ring that represents the same physical server.

For example:
- Physical Server A gets virtual positions A-1, A-2, A-3, A-4.
- Physical Server B gets virtual positions B-1, B-2, B-3, B-4.
- Physical Server C gets virtual positions C-1, C-2, C-3, C-4.

When a key maps to A-3, it is still stored on physical Server A.

~~~mermaid
flowchart TD
  A["Physical server A"] --> A1["Virtual nodes A-1, A-2, A-3"]
  B["Physical server B"] --> B1["Virtual nodes B-1, B-2, B-3"]
  C["Physical server C"] --> C1["Virtual nodes C-1, C-2, C-3"]
  A1 --> R["Hash ring positions"]
  B1 --> R
  C1 --> R
~~~

Virtual nodes help:
- Spread keys more evenly.
- Reduce the effect of unlucky server positions.
- Give larger machines more virtual nodes if they have more capacity.
- Make it easier to redistribute work when servers join or leave.

More virtual nodes usually improve distribution, but they also add metadata and management work.

### 15.8 What happens when a server is removed?

Suppose Server B fails or is removed.

Its ring positions disappear. Keys that were assigned to B move to the next eligible server clockwise. Keys assigned to other unaffected ring ranges generally stay where they were.

In a real data store, moving ownership is not enough. The system must also make sure the actual data exists on the new owner, often using replication and data transfer.

### 15.9 Consistent hashing is not the same as ordinary load balancing

This distinction is important.

A normal load balancer often tries to spread independent requests across healthy application servers.

Consistent hashing tries to send the same key to the same node, and to minimize how many keys move when the node pool changes.

Examples:
- Normal request balancing: send a product page request to a healthy app server.
- Consistent hash routing: send cache key \`product:123\` to the cache node responsible for that key.

It can be used as part of a load-balancing or routing system, but it solves a different problem from round robin.

### 15.10 Limitations of consistent hashing

- It does not guarantee perfectly equal load.
- A very popular key can overload its owner; this is a hot-key problem.
- Virtual nodes reduce uneven distribution but do not eliminate hot keys.
- When nodes change, data still needs to be copied or rebuilt.
- Replication is needed if data must survive a node failure.

Use consistent hashing when stable key ownership and limited remapping are important—not automatically for every HTTP request.

## 16. Health checks: how does the balancer know a server is working?

A load balancer should not send traffic to a server that cannot handle requests.

A **health check** is a repeated test of a backend.

For example, the balancer may call:

\`GET /health\`

The server replies:
- Healthy: it can receive traffic.
- Unhealthy: it should not receive new traffic.

But a health check must be designed carefully.

### Liveness check

Question: Is the application process alive, or is it stuck so badly that it should be restarted?

### Readiness check

Question: Is this instance ready to receive real user traffic?

A process may be alive but not ready. For example, it may still be loading configuration or connecting to its database.

~~~mermaid
flowchart TD
  A["Backend instance starts"] --> B["Liveness check"]
  B --> C{"Process alive?"}
  C -->|"No"| D["Restart / mark unhealthy"]
  C -->|"Yes"| E["Readiness check"]
  E --> F{"Ready for user traffic?"}
  F -->|"No"| G["Do not send new requests"]
  F -->|"Yes"| H["Add to healthy backend pool"]
~~~

Do not make every health check depend on every downstream service. If a shared database has a short issue, marking every application instance unhealthy may create a restart storm and make recovery worse. Decide what the check is intended to prove.

## 17. Connection draining: how to remove a server safely

Imagine you want to deploy a new version of your application. You must stop an old server.

If you shut it down immediately, users with requests currently running may get errors.

**Connection draining** means:
1. Stop sending new requests to that server.
2. Allow requests already in progress to finish.
3. Wait for a configured period.
4. Close remaining connections according to policy.
5. Shut down the server.

This is useful during deployments and when reducing the number of servers.

## 18. Service discovery: how does the balancer find the servers?

In a small setup, you may know the addresses of the backend servers:
- 10.0.0.1
- 10.0.0.2
- 10.0.0.3

But in a cloud environment, servers are created and removed automatically. Their addresses can change.

**Service discovery** is the process of finding the current available instances of a service.

Imagine your application asks: "Where are the healthy payment-service instances?"

A discovery system provides the current addresses.

Common approaches:

1. **DNS-based discovery:** A service name resolves to one or more addresses.
2. **Service registry:** A registry stores service names and their available instances.
3. **Client-side discovery:** The client asks the registry and chooses an instance.
4. **Server-side discovery:** The client sends to a load balancer or proxy, which chooses an instance.

~~~mermaid
flowchart TD
  A["Payment service instances start"] --> R["Service registry"]
  B["Instances stop / fail"] --> R
  C["Load balancer asks for healthy instances"] --> R
  R --> D["Current healthy addresses"]
  D --> C
  C --> E["Forward request to selected instance"]
~~~

Service discovery answers "Which instances exist?" Load balancing answers "Which instance should handle this request?" They work together, but they are not the same thing.

## 19. Put the concepts together: a shopping website

~~~mermaid
flowchart TD
  U["Browser / mobile app"] --> DNS["DNS"]
  DNS --> LB["Layer 7 load balancer"]
  LB --> H{"Health and routing rules"}
  H --> A["Product backend A"]
  H --> B["Product backend B"]
  H --> C["Product backend C"]
  A --> DB[("Shared database")]
  B --> DB
  C --> DB
~~~

Request flow:
1. DNS directs the user to the load balancer.
2. The L7 load balancer receives the HTTP request.
3. It checks which backend instances are healthy.
4. It applies a balancing algorithm.
5. The selected backend processes the request.
6. The backend reads or writes shared data.
7. The response returns to the user.

For a separate cache tier, consistent hashing may map a key such as \`product:123\` to a particular cache node. That is a different routing decision from choosing which application server handles the HTTP request.

## 20. A small Python exercise: compare round robin and weighted distribution

This code is only a learning simulation. It does not implement a production load balancer.

~~~python
from itertools import cycle

# Round robin: every server gets one turn.
servers = ["A", "B", "C"]

for request_number, server in enumerate(cycle(servers), start=1):
    if request_number > 6:
        break
    print(f"Request {request_number} -> {server}")

# Weighted example: A gets 5 turns, B gets 3, C gets 2.
weighted_servers = ["A"] * 5 + ["B"] * 3 + ["C"] * 2

print("Weighted sequence:")
for request_number, server in enumerate(weighted_servers, start=1):
    print(f"Request {request_number} -> {server}")
~~~

Try changing the weights. Notice that the distribution changes.

## 21. Interview questions with detailed answers

**Q1. What is a load balancer?**  
It is a component that accepts incoming traffic and forwards each request or connection to a selected backend instance. It helps distribute work, remove unhealthy instances from service, and support horizontal scaling.

**Q2. Why do we need a load balancer when we have multiple servers?**  
Clients need a stable entry point and a way to choose among multiple backend instances. The load balancer provides that entry point and selection logic.

**Q3. What is the difference between L4 and L7 load balancing?**  
L4 uses network and transport information such as IP, port and protocol. L7 understands application-level information such as HTTP host, path, method and headers. L7 can make more detailed routing decisions but needs to process more application information.

**Q4. Explain round robin.**  
It sends traffic to each backend in sequence. It is simple, but assumes servers and request costs are similar.

**Q5. When would you use weighted round robin?**  
When backend instances have different capacities or when traffic needs to be shifted gradually between versions.

**Q6. Why might least connections be better than round robin?**  
When connection durations differ significantly, least connections can avoid sending more connections to a server that already has many active ones. It is still only an approximation of real workload.

**Q7. What is sticky session?**  
It is a routing rule that tries to send the same client to the same backend. It can help applications that keep session data locally, but shared session storage is often a more flexible design.

**Q8. What problem does consistent hashing solve?**  
It reduces the number of keys that need to move when nodes are added or removed. This is useful for distributed caches and data partitioning.

**Q9. What are virtual nodes?**  
They are multiple positions on a consistent-hashing ring that represent one physical server. They help distribute keys more evenly and support servers with different capacities.

**Q10. Is consistent hashing the same as round robin?**  
No. Round robin cycles through servers for successive requests. Consistent hashing maps a key to a stable owner and tries to minimize remapping when the server pool changes.

**Q11. What is a health check?**  
A test used to decide whether a backend instance should receive traffic. Readiness checks whether it can serve traffic; liveness checks whether the process should continue running.

**Q12. What is connection draining?**  
It stops new traffic from going to a server while allowing existing work to finish before the server is removed.

**Q13. Does a load balancer solve database overload?**  
No. It can distribute application traffic, but if all application instances depend on one overloaded database, the database remains the bottleneck.

## 22. Exercises with worked solutions

### Exercise 1: Choose an algorithm

You have three identical application servers. Requests take roughly the same time.

**Answer:** Round robin is a reasonable simple starting point. It distributes requests evenly over time.

### Exercise 2: Different server sizes

Server A has twice the capacity of Server B. What technique could help?

**Answer:** Weighted round robin can assign A a larger share. For example, A weight 2 and B weight 1 gives A roughly two-thirds of similar requests. Monitor actual CPU, latency and errors because capacity is not always exactly proportional to a weight.

### Exercise 3: Long-running connections

Some requests keep connections open for a long time. What algorithm might help?

**Answer:** Least connections may distribute connections more sensibly than round robin. But connection count is not the same as CPU or memory load, so also monitor actual resource use.

### Exercise 4: Cache servers are added

A cache uses \`hash(key) % N\`. The team adds a fourth cache server. Many keys now point to different servers and the database traffic jumps. What can help?

**Answer:** Consistent hashing can reduce how many keys move when the node count changes. Virtual nodes can improve distribution. The system still needs a plan to warm or transfer data and protect the database during cache misses.

### Exercise 5: One server is alive but still starting

Should it receive user traffic?

**Answer:** No. Liveness may say the process exists, but readiness should remain false until the server is ready to serve requests.

### Exercise 6: A server is being shut down for deployment

What should happen?

**Answer:** Remove it from the set of servers receiving new traffic, allow in-flight requests to finish, then shut it down. This is connection draining.

### Exercise 7: Is consistent hashing the best choice for every API request?

**Answer:** No. For ordinary stateless requests, round robin, least requests, or another load-balancing policy may be more suitable. Consistent hashing is useful when the same key should map to the same node, such as cache keys or data partitions.

## 23. Chapter recap

A load balancer is the traffic director in front of multiple backend instances. L4 balances using network and transport information; L7 can understand HTTP requests. Algorithms such as round robin, weighted round robin, least connections and random choice decide where work goes.

Consistent hashing solves a different but related problem: keeping keys assigned to stable nodes while reducing how many keys move when nodes are added or removed. Virtual nodes help make the distribution more balanced.

Health checks keep traffic away from unhealthy instances. Readiness tells us whether a server can receive traffic. Connection draining allows safe shutdown. Service discovery keeps track of which instances currently exist.

The main lesson: understand the problem each technique solves before choosing it.
