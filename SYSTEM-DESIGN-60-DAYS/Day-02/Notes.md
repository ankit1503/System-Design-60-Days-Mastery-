# Day 02 — How to Handle More Users: Scaling a Website

> **Today's goal:** Understand why one server becomes too busy, how to add more power, how to use multiple servers, and why saving user information in the right place matters.

## 1. Imagine a small shop

You open a small online shop. At first, only 20 people visit each day. One computer runs the website and handles every request.

After an advertisement, 5,000 people visit. The website becomes slow. Some users cannot open the product page.

What happened?

The shop became more popular, but the computer still has the same limits. It has a limited amount of:
- CPU: the part that performs calculations.
- Memory (RAM): temporary working space.
- Disk: space for saved files and data.
- Network capacity: how much data it can send and receive.

The website needs a way to handle more work. This is called **scaling**.

## 2. What does scaling mean?

Scaling means changing the system so it can handle more users or more work.

There are two basic ways.

### 2.1 Vertical scaling: make one server bigger

Imagine your shop has one cashier. During busy hours, you replace the cashier's small counter with a much bigger counter and a faster computer.

In a server, vertical scaling means giving one machine more CPU, RAM, or storage.

~~~mermaid
flowchart TD
  A["Small server<br/>2 CPU, 4 GB RAM"] --> B["Bigger server<br/>8 CPU, 32 GB RAM"]
~~~

**Good points:**
- Easy to understand.
- Often requires fewer code changes.
- Useful when the application is still small.

**Problems:**
- Bigger machines cost more.
- There is a maximum size.
- If that one machine fails, the service may stop.

### 2.2 Horizontal scaling: use more servers

Instead of making one cashier faster, open more counters and let customers use different counters.

For a website, horizontal scaling means running the application on multiple machines.

~~~mermaid
flowchart LR
  U["Users"] --> L["Traffic distributor"]
  L --> A["Server 1"]
  L --> B["Server 2"]
  L --> C["Server 3"]
~~~

A traffic distributor (later called a load balancer) sends requests to the available servers.

**Good points:**
- Add more servers when traffic grows.
- One server can fail while others continue, if the system is designed for it.
- Capacity can grow gradually.

**Problems:**
- More machines mean more coordination.
- All servers must access shared data correctly.
- Deployment, monitoring and debugging become more complex.

## 3. When should we use each one?

| Situation | Possible choice |
|---|---|
| Small application, low traffic | One server |
| One server is running out of RAM/CPU | Bigger server first |
| Traffic keeps growing | Multiple application servers |
| Need to survive one server failure | Multiple servers across failure zones |
| Database is the bottleneck | Improve database design or scale the database |

A useful lesson: horizontal scaling is powerful, but it is not free. Start simple and add complexity when there is a real reason.

## 4. The first problem with multiple servers: where is the user's information?

Imagine you log in on Server 1. The server remembers that you are logged in using its own memory.

Then your next request goes to Server 2. Server 2 has never seen you. It says, "I don't know who you are."

This is a problem.

~~~mermaid
sequenceDiagram
  participant U as User
  participant L as Traffic distributor
  participant S1 as Server 1
  participant S2 as Server 2
  U->>L: Login
  L->>S1: Request
  S1->>S1: Save login only in its memory
  S1-->>U: Login successful
  U->>L: Open profile
  L->>S2: Next request
  S2-->>U: Login information not found
~~~

We need a better way to store information that every server can access.

## 5. Stateless servers: a simple explanation

A server is called **stateless** when it does not depend on its own temporary memory to remember important information between requests.

Instead, shared information is stored somewhere all application servers can access, such as:
- A database.
- A shared cache such as Redis.
- A secure session store.
- A signed authentication token, when appropriate.

~~~mermaid
flowchart TD
  U["User"] --> L["Traffic distributor"]
  L --> S1["Server 1"]
  L --> S2["Server 2"]
  L --> S3["Server 3"]
  S1 --> D[("Shared database / session store")]
  S2 --> D
  S3 --> D
~~~

Now any server can handle the next request because the important information is not trapped inside one server.

### Real-life example: shopping cart

Bad approach:
- User adds a phone to the cart.
- Server 1 stores the cart only in its RAM.
- Next request reaches Server 2.
- The cart appears empty.

Better approach:
- Store the cart in a shared database or cache.
- Every server can read the same cart.
- The user can reach any server and still see the items.

## 6. Does stateless mean the application stores no data?

No. This is a common misunderstanding.

Stateless means the application server does not rely on its own local memory to remember the user's previous request. The system still stores data in databases, caches, or other shared services.

For example:
- User profile: database.
- Shopping cart: database or shared cache.
- Login session: shared session store or token.
- Temporary calculation inside one request: server memory is fine.

## 7. What is a load balancer?

A load balancer is like a person at the entrance of a busy shop who sends customers to different counters.

It receives incoming requests and forwards them to application servers.

~~~mermaid
flowchart LR
  U1["User A"] --> LB["Load balancer"]
  U2["User B"] --> LB
  U3["User C"] --> LB
  LB --> S1["App server 1"]
  LB --> S2["App server 2"]
  LB --> S3["App server 3"]
~~~

It can use different rules:
- Send requests one by one to each server.
- Send more work to powerful servers.
- Prefer servers with fewer active requests.
- Avoid servers that are unhealthy.

We will study these rules in detail in Day 10.

## 8. What happens when one server fails?

Suppose there are three servers and Server 2 crashes.

A good load balancer checks which servers are healthy. It stops sending new requests to Server 2 and continues using Server 1 and Server 3.

~~~mermaid
flowchart TD
  U["Users"] --> LB["Load balancer"]
  LB --> A["Server 1: Healthy"]
  LB --> B["Server 2: Failed"]
  LB --> C["Server 3: Healthy"]
  LB -. "No new traffic" .-> B
~~~

But remember: if all three servers depend on one database and that database fails, the website may still stop working. Adding application servers does not automatically remove every single point of failure.

## 9. How many servers do we need?

Do not guess. Measure the work.

For example:
- One server can safely handle 500 requests per second in our test.
- The website receives 1,200 requests per second.
- We may need at least three servers to handle the average load with some spare capacity.

This is only a rough starting point. Real capacity depends on request complexity, database usage, memory, network, and traffic spikes. Later we will learn how to estimate capacity properly.

## 10. A small practical experiment

You can simulate the idea using Python. Each server is represented by a function.

~~~python
servers = ["server-1", "server-2", "server-3"]
next_server = 0

def choose_server():
    global next_server
    server = servers[next_server]
    next_server = (next_server + 1) % len(servers)
    return server

for request_number in range(9):
    print(request_number + 1, "->", choose_server())
~~~

This is a tiny example of round-robin distribution. It does not check whether a server is healthy or how busy it is. A real load balancer does more.

## 11. Interview example: scale a simple URL shortener

Remember yesterday's URL shortener.

At first:
- One backend server receives create and redirect requests.
- One database stores short-code mappings.

As users grow:
1. Run multiple copies of the backend.
2. Put a load balancer in front.
3. Keep link data in a shared database.
4. Do not store important link mappings only in backend RAM.
5. Later, add a cache for popular short links if the database is receiving too many repeated reads.

~~~mermaid
flowchart TD
  U["Users"] --> LB["Load balancer"]
  LB --> A["URL service 1"]
  LB --> B["URL service 2"]
  LB --> C["URL service 3"]
  A --> R[("Shared database")]
  B --> R
  C --> R
~~~

Notice that we did not add Kafka, Kubernetes or microservices. We solved the problem with only the pieces we needed.

## 12. Questions with answers

**Q1. What is vertical scaling?**  
Making one server bigger by adding CPU, RAM, or storage.

**Q2. What is horizontal scaling?**  
Adding more servers and distributing requests among them.

**Q3. Which is easier?**  
Vertical scaling is usually easier at the beginning. Horizontal scaling can grow further but introduces coordination and shared-state challenges.

**Q4. What is a stateless application server?**  
A server that does not depend on its own local memory to remember information between user requests. Shared state is stored in a database, cache, session store, or another shared system.

**Q5. Does adding three backend servers mean the database can handle three times more traffic?**  
No. The database may become the bottleneck because all three servers send it requests.

**Q6. Why do we need a load balancer?**  
To distribute incoming work across servers and stop sending new traffic to unhealthy servers.

## 13. Exercises with solutions

### Exercise 1: One server is using 100% CPU

**Question:** What can you do?

**Solution:** First measure what is using CPU. Optimize slow code or queries. If the machine is simply too small, increase its capacity. If the application can run on multiple instances, add servers behind a load balancer. Do not add servers before checking whether the database or another dependency is the real bottleneck.

### Exercise 2: Cart disappears after refresh

**Question:** What might be wrong?

**Solution:** The cart may exist only in browser or server memory and may not be saved correctly. Store it in persistent or shared storage and associate it with the authenticated user or a secure guest-cart identifier.

### Exercise 3: Server 2 crashes

**Question:** How can the website continue working?

**Solution:** Run multiple application instances. Use health checks so the load balancer stops sending new requests to the failed instance. Make sure user data is stored outside that instance and that the database also has an availability plan.

### Exercise 4: Should every small website use ten servers?

**Solution:** No. More servers add cost and operational complexity. Start with the simplest design that meets expected traffic and reliability needs. Scale when measurements show a limit.

## 14. What you should be able to explain

- Why a server becomes slow when users increase.
- Vertical scaling versus horizontal scaling.
- What a load balancer does.
- Why local server memory causes problems with multiple servers.
- What stateless means—and what it does not mean.
- Why a shared database can become the next bottleneck.

## 15. Chapter recap

A popular website needs more capacity. You can make one server bigger or use multiple servers. Multiple servers need a way to distribute requests and share important user data. A stateless application server does not keep important session data only in its own memory. This makes it easier to add servers and survive individual server failures.

The next chapter explains how to know whether a system is actually fast or slow.
