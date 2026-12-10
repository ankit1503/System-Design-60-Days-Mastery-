# Day 04 — Back-of-the-Envelope Estimation: Calculate Before You Design

> **Today's goal:** Learn how to estimate users, requests, storage, bandwidth, and server capacity before choosing an architecture. Every term and formula is explained from the beginning. You do not need advanced mathematics—only multiplication, division, and clear assumptions.

## 1. Why do system designers do calculations?

Imagine you are asked to design a photo-sharing application.

Before choosing servers or databases, you should ask:
- How many people will use the application?
- How many photos will they upload?
- How many people will view those photos?
- How large is each photo?
- How much data will we store after one year?
- How many requests will arrive at the busiest moment?

Why ask these questions?

Because a system used by 100 people can be designed very differently from a system used by 100 million people.

For a small app, one application server and one database might be enough. For a huge app, you may need many application servers, object storage, a CDN, database replicas, and data partitioning.

**Back-of-the-envelope estimation** means doing quick calculations on paper to understand the approximate size of a system before building it.

It does not give an exact answer. It helps you avoid designs that are obviously too small, too expensive, or unnecessarily complicated.

## 2. First understand the basic words

Before using formulas, let's understand the terms.

### 2.1 User

A user is a person who uses the application. But "number of users" can mean different things.

**Registered users:** Everyone who has created an account. Many may never use the app again.

**Daily Active Users (DAU):** The number of different users who use the app in one day.

**Monthly Active Users (MAU):** The number of different users who use the app during a month.

Example:
- 10 million people have registered.
- 2 million people use the app today.
- 7 million people used the app at least once this month.

Then:
- Registered users = 10 million.
- DAU = 2 million.
- MAU = 7 million.

For traffic estimates, DAU is often more useful than registered users because active users generate requests.

### 2.2 Request

A request is one message from a client asking a server to do something.

Examples:
- Open the home page.
- Fetch a product.
- Load a profile picture.
- Add an item to a cart.
- Submit an order.

One user action may create multiple requests. For example, opening a shopping home page might fetch banners, product lists, recommendations, and profile data separately.

So do not assume one app opening equals one request.

### 2.3 Requests per second (RPS) and queries per second (QPS)

These describe how many operations happen in one second.

- **RPS:** Requests per second.
- **QPS:** Queries per second, often used for database or service queries.

People sometimes use these terms loosely. Be clear about what you are counting.

Example:
- A server receives 100 requests every second.
- Its incoming request rate is 100 RPS.

If each request causes 3 database queries, the database may receive around 300 queries per second, before considering caching or other effects.

### 2.4 Average traffic and peak traffic

Traffic does not arrive evenly throughout the day.

Imagine a food-delivery app:
- Very few people order at 4 AM.
- Many people order around lunch.
- Many people order again around dinner.

**Average traffic** is the total work spread evenly across the time period.

**Peak traffic** is the busier rate reached during a high-traffic period.

A service designed only for average traffic may fail during a sale or busy evening.

### 2.5 Storage

Storage is the amount of data the system must keep.

Examples:
- User profile data.
- Product details.
- Order records.
- Photos and videos.
- Logs and analytics.

We usually estimate storage as bytes, KB, MB, GB, or TB.

### 2.6 Bandwidth

Bandwidth is the amount of data a network connection can carry in a period of time.

Think of a road:
- A narrow road carries fewer cars at once.
- A wide road can carry more cars at once.

For a network, bandwidth is commonly measured in bits per second (bps), Mbps, or Gbps.

### 2.7 Concurrency

Concurrency means how many requests are being worked on at the same time.

Imagine a restaurant:
- 20 customers are currently being served.
- Another 10 are waiting.
- The restaurant has 20 tables occupied.

The number being served at the same time is similar to concurrency.

A request that takes 2 seconds occupies resources longer than a request that takes 20 milliseconds. So slow requests can increase concurrency even if the number of new requests does not change.

## 3. Learn the units before calculating

These units are easy to mix up.

### Time units

| Unit | Equivalent |
|---|---:|
| 1 minute | 60 seconds |
| 1 hour | 3,600 seconds |
| 1 day | 86,400 seconds |
| 1 week | 604,800 seconds |
| 30 days | 2,592,000 seconds |
| 1 year (365 days) | 31,536,000 seconds |

Why do we need seconds? Because server traffic is often measured per second, while user activity is described per day or month.

### Data units

For the decimal units used in most network and storage estimates:

| Unit | Bytes |
|---|---:|
| 1 KB | 1,000 bytes |
| 1 MB | 1,000 KB |
| 1 GB | 1,000 MB |
| 1 TB | 1,000 GB |

Computing systems sometimes use binary units (KiB, MiB, GiB), where each step is 1,024 rather than 1,000. For interview estimates, state which convention you are using. The difference is usually not important for a rough estimate, but it matters in precise capacity planning.

### Bits versus bytes

This is a very common mistake.

- Small **b** means bit.
- Capital **B** means byte.
- 1 byte = 8 bits.

So:
- 8 Mbps = 1 MB/s, approximately.
- 100 MB/s = 800 Mbps, approximately.

Storage is commonly discussed in bytes. Network bandwidth is commonly discussed in bits per second.

## 4. A simple estimation method

Use the same process for most system-design questions:

1. Write down what the system does.
2. Identify the users and their activity.
3. Make assumptions where the question gives no numbers.
4. Calculate average traffic.
5. Estimate peak traffic.
6. Calculate storage and bandwidth.
7. Estimate concurrency and server capacity.
8. Add room for growth and failures.
9. Check whether the numbers make sense.

**Important:** Say your assumptions out loud. An interviewer is interested in your reasoning, not just the final number.

## 5. Calculation 1: how many requests arrive each second?

Let's use a shopping application.

Assume:
- 1 million daily active users.
- Each user makes 20 API requests per day.

### Step 1: Calculate total requests per day

1,000,000 users × 20 requests/user/day

= 20,000,000 requests/day.

That is 20 million requests each day.

### Step 2: Convert one day into seconds

1 day = 86,400 seconds.

### Step 3: Divide daily requests by seconds per day

20,000,000 ÷ 86,400

≈ 231 requests per second.

So average traffic is approximately 231 RPS.

~~~mermaid
flowchart TD
  A["1 million daily active users"] --> B["20 requests per user per day"]
  B --> C["20 million requests each day"]
  C --> D["Divide by 86,400 seconds"]
  D --> E["About 231 requests per second"]
~~~

### Why do we divide by 86,400?

We know how many requests happen during a full day. But we want to know how many happen in one second on average.

Dividing the daily total by the number of seconds spreads those requests evenly across the day.

This is an average. Real traffic is not evenly spread.

## 6. Calculation 2: estimate peak traffic

Suppose the shopping app receives more traffic in the evening.

We assume peak traffic is 5 times the daily average.

Average RPS = 231.

Peak RPS = 231 × 5 = 1,155 RPS.

So we plan for roughly 1,155 requests per second during the busy period.

### Where did the factor 5 come from?

It is an assumption, not a universal rule. The peak factor should ideally come from real traffic measurements or product expectations.

In an interview, say:

"I do not have the actual traffic curve, so I will assume peak traffic is five times average. I can revise this if we learn more."

That is better than pretending the number is exact.

### What if peak traffic is 10 times average?

231 × 10 = 2,310 RPS.

This shows why assumptions matter. A different peak factor changes the capacity plan.

## 7. Calculation 3: read traffic versus write traffic

Not every request does the same kind of work.

**Read request:** Gets existing information. Example: open a product page.

**Write request:** Changes or creates information. Example: place an order.

A system's read/write ratio tells us how much traffic is reading compared with writing.

Suppose:
- Total traffic = 1,000 requests/second.
- 90% are reads.
- 10% are writes.

Read RPS = 1,000 × 0.90 = 900.

Write RPS = 1,000 × 0.10 = 100.

Why does this matter?

Reads and writes can stress a database differently. A read-heavy application may benefit from caching and read replicas. A write-heavy application may need a database and data model designed for high write volume.

Do not add these technologies automatically. First estimate the traffic and find the bottleneck.

## 8. Calculation 4: how much storage do we need?

Let's build a photo-sharing application.

Assume:
- 100,000 photos uploaded every day.
- Average photo size = 2 MB.

### Step 1: Calculate daily storage

100,000 photos × 2 MB/photo

= 200,000 MB per day.

Using decimal units:

200,000 MB ÷ 1,000 = 200 GB per day.

### Step 2: Calculate yearly storage

200 GB/day × 365 days

= 73,000 GB/year

= about 73 TB/year.

This is the size of the original uploaded photos only.

~~~mermaid
flowchart TD
  A["100,000 photos per day"] --> B["2 MB per photo"]
  B --> C["200,000 MB per day"]
  C --> D["About 200 GB per day"]
  D --> E["Multiply by 365 days"]
  E --> F["About 73 TB per year"]
~~~

### Step 3: Include other copies and files

A photo service may also create:
- Small thumbnails.
- Medium-sized previews.
- Different formats for different devices.
- Backups.
- Replicas for availability.
- Metadata such as owner, upload time and privacy settings.

If the system stores three full copies of the original photo data, then:

73 TB × 3 = 219 TB per year.

But be careful: three copies is an assumption. A thumbnail is not another full-size copy. State exactly what is included.

### What is replication?

Replication means keeping additional copies of data on other machines or locations.

Why?
- If one storage machine fails, another copy may still exist.
- Data can be served closer to users.
- It can improve availability and sometimes read capacity.

Replication increases storage cost. We will study it in a later database chapter.

## 9. Calculation 5: estimate database storage

Suppose an online store creates 1 million orders per day.

Assume one order record uses approximately 1 KB for its basic stored fields.

Daily raw data:

1,000,000 × 1 KB = 1,000,000 KB.

Using decimal units, that is about 1 GB per day.

For one year:

1 GB × 365 = 365 GB.

Is the actual database disk usage exactly 365 GB? No.

The database also stores:
- Indexes, which help find rows quickly.
- Transaction logs, which help recover changes.
- Extra metadata.
- Replicas or backups, depending on architecture.

If indexes add an estimated 30% overhead, one rough estimate becomes:

365 GB × 1.30 = 474.5 GB.

This is still only an estimate. Measure actual row sizes and index sizes when building the real system.

## 10. Calculation 6: estimate bandwidth

Let's understand bandwidth with an image-download example.

Assume:
- 1,000 users download an image every second.
- Each image is 5 MB.

### Step 1: Calculate data sent each second

1,000 × 5 MB = 5,000 MB/s.

That is 5 GB/s.

### Step 2: Convert bytes into bits

Network bandwidth is commonly measured in bits per second.

1 byte = 8 bits.

5 GB/s × 8 = 40 Gbit/s.

So the system needs to deliver roughly 40 gigabits every second for this traffic assumption.

That is a large amount of network traffic.

### How can we reduce the load on the main server?

- Resize images so mobile devices do not download huge originals.
- Compress images where appropriate.
- Use a CDN to serve copies closer to users.
- Cache images so repeated downloads do not always reach the origin server.

A CDN and caching will be explained in later chapters. For now, understand that bandwidth estimates can influence architecture choices.

## 11. Calculation 7: estimate concurrency

We learned in Day 03 that latency is the time a request takes.

Now connect that to concurrency.

**Requests in progress** are requests that have started but have not finished yet.

Imagine:
- 100 requests arrive every second.
- Each request takes 0.5 seconds to finish.

At any moment, some requests are still being processed while new ones arrive.

A useful relationship is:

**Average concurrency = Arrival rate × Average time in the system**

Here:
- Arrival rate = 100 requests/second.
- Average time = 0.5 seconds.

Average concurrency = 100 × 0.5 = 50 requests in progress.

### Another example

Suppose traffic stays at 100 requests/second, but the database becomes slow. Average request time rises to 2 seconds.

Concurrency = 100 × 2 = 200 requests in progress.

Traffic did not increase, but four times as many requests are now in progress.

Why does that matter?
- More memory may be used.
- More worker threads may be occupied.
- More database connections may remain busy.
- Requests may wait longer, creating even more pressure.

This relationship is known as **Little's Law** in queueing theory. You do not need to memorize the name to use the idea.

~~~mermaid
flowchart TD
  A["100 requests arrive each second"] --> B["Average request time: 0.5 seconds"]
  B --> C["About 50 requests in progress"]
  D["Same 100 requests per second"] --> E["Request time rises to 2 seconds"]
  E --> F["About 200 requests in progress"]
~~~

The calculation assumes a stable average flow over the measurement period. Real systems have bursts, queues and changing response times, so use it as an estimate.

## 12. Calculation 8: estimate how many application servers are needed

Suppose a load test shows that one application server can safely handle 200 requests per second while meeting your latency target.

Your estimated peak traffic is 1,000 requests per second.

Minimum servers based only on that test:

1,000 ÷ 200 = 5 servers.

Should you run exactly five? Usually not.

Why?
- Traffic can exceed the estimate.
- One server may fail.
- Server capacity can vary with request complexity.
- CPU and memory need spare capacity.
- Deployments may temporarily remove servers.

Suppose you want 30% spare capacity. One simple planning estimate is:

Required capacity = peak traffic ÷ target utilization.

If target utilization is 70%:

1,000 ÷ 0.70 = 1,429 requests/second of installed capacity.

If each server safely handles 200 RPS:

1,429 ÷ 200 = 7.15.

Round up to 8 servers.

This is a planning estimate, not a guarantee. You must load-test the real application and include failure scenarios. For example, test whether the remaining seven servers can handle the traffic if one of eight fails.

## 13. Complete worked example: estimate a URL shortener

Now combine the concepts.

Imagine an interviewer asks:

"Design a URL-shortening service like Bitly. Estimate its traffic and storage."

We will make assumptions. These are example numbers, not claims about a real service.

### Step 1: State assumptions

- 10 million new short links are created each month.
- 100 million redirects happen each month.
- Each saved link record uses about 500 bytes before database overhead.
- We keep links for one year.
- Peak redirect traffic is 10 times average.

### Step 2: Estimate link creation traffic

There are 2,592,000 seconds in 30 days.

10,000,000 ÷ 2,592,000

≈ 3.86 new links per second on average.

### Step 3: Estimate redirect traffic

100,000,000 ÷ 2,592,000

≈ 38.6 redirects per second on average.

Peak redirects:

38.6 × 10 ≈ 386 redirects per second.

The system is read-heavy: redirects are much more frequent than link creation.

### Step 4: Estimate storage

10 million links per month × 12 months

= 120 million links per year.

120 million × 500 bytes

= 60 billion bytes

≈ 60 GB of raw mapping data per year.

Indexes, metadata, replicas and backups increase this requirement.

### Step 5: What does this tell us about the design?

- Redirect traffic is much higher than creation traffic.
- The redirect lookup should be fast.
- Popular links may be requested repeatedly, so caching may help.
- The database must store mappings durably.
- The service should be tested for the expected peak redirect rate.
- We should not choose sharding or a complex distributed database without evidence that a simpler database cannot meet the requirements.

~~~mermaid
flowchart TD
  A["10 million links created per month"] --> B["3.86 creates per second average"]
  C["100 million redirects per month"] --> D["38.6 redirects per second average"]
  D --> E["10x peak assumption"]
  E --> F["386 peak redirects per second"]
  A --> G["120 million links per year"]
  G --> H["About 60 GB raw mapping data"]
~~~

## 14. How estimates help choose architecture

Estimates do not directly tell you "Use Kafka" or "Use Cassandra." They tell you what problems to investigate.

| What you estimate | What it helps you decide |
|---|---|
| High application RPS | Number and size of application instances |
| High peak traffic | Spare capacity and autoscaling plan |
| Many reads of the same data | Whether a cache may help |
| Large file storage | Whether object storage is suitable |
| High network bandwidth | Whether CDN, compression or resizing is needed |
| Large write volume | Database write capacity and partitioning needs |
| Large concurrency | Worker limits, connection pools and queue management |
| Long retention period | Storage growth and data deletion policy |

A good design starts with the simplest architecture that meets the estimated needs. Add complexity only when a requirement or measurement justifies it.

## 15. Common mistakes to avoid

1. **Using registered users as active users.** Not every registered user makes requests every day.
2. **Assuming one user action equals one request.** A screen can trigger many API calls.
3. **Using average traffic as peak traffic.** Busy periods can be much higher.
4. **Mixing MB and Mb.** Remember that one byte is eight bits.
5. **Ignoring retention.** Data kept for five years needs more storage than data kept for 30 days.
6. **Ignoring replicas and indexes.** Raw application data is not the entire storage requirement.
7. **Treating assumptions as facts.** Say which values are estimated.
8. **Adding huge safety factors without explanation.** Explain the desired headroom and failure scenario.
9. **Choosing technology from one number.** Validate with real workloads and benchmarks.

## 16. Interview method: how to explain your estimate

When the interviewer asks you to estimate a system, use this speaking pattern:

1. "I will first define the assumptions."
2. "I will estimate active users and actions per user."
3. "I will convert daily requests into average requests per second."
4. "I will estimate peak traffic separately."
5. "I will calculate read and write traffic."
6. "I will estimate storage growth and retention."
7. "I will estimate bandwidth and concurrency if they affect the design."
8. "I will use these numbers to identify likely bottlenecks and choose a simple initial architecture."

Show your calculation. Keep the units next to the numbers. If the interviewer changes an assumption, update the calculation instead of starting over.

## 17. Interview questions with detailed answers

**Q1. What is back-of-the-envelope estimation?**  
It is a quick way to estimate traffic, storage, bandwidth, and capacity using simple assumptions and arithmetic. It helps identify the scale of a system before detailed design.

**Q2. What is DAU?**  
Daily Active Users: the number of distinct users who use the product on a particular day.

**Q3. What is the difference between DAU and registered users?**  
Registered users include everyone with an account. DAU counts only users active on a given day. DAU is usually more useful for estimating daily traffic.

**Q4. What is RPS?**  
Requests per second: the number of requests received or handled each second. Always say whether you mean incoming requests, successful requests, or another measured count.

**Q5. Why calculate peak RPS?**  
Traffic is not evenly distributed. A system can handle the daily average but fail during a busy period. Peak estimates help plan capacity and headroom.

**Q6. What is a read-heavy system?**  
A system where read operations happen much more often than write operations. A product catalogue or URL redirect service may be read-heavy.

**Q7. Why estimate storage over time?**  
Data accumulates. The system must have enough capacity for the retention period, not just the first day.

**Q8. What is the difference between storage and bandwidth?**  
Storage is how much data is kept. Bandwidth is how much data can be transferred per second.

**Q9. Why do we multiply bytes by eight for network calculations?**  
Network rates are commonly expressed in bits per second, while file sizes are commonly expressed in bytes. One byte contains eight bits.

**Q10. What is concurrency?**  
The number of requests or tasks in progress at the same time. It is affected by both incoming request rate and how long each request takes.

**Q11. If request rate stays constant but latency increases, what happens to concurrency?**  
Average concurrency increases. More requests remain in progress because each one takes longer to finish.

**Q12. How do you estimate the number of servers?**  
Measure how much traffic one server can handle while meeting latency and error targets. Divide the required peak capacity by that safe per-server capacity, then include headroom and failure scenarios.

## 18. Exercises with fully worked solutions

### Exercise 1: Calculate average RPS

**Question:** A video application has 2 million DAU. Each active user makes 15 API requests per day. Estimate average RPS.

**Solution:**

Daily requests = 2,000,000 × 15

= 30,000,000 requests/day.

Seconds per day = 86,400.

Average RPS = 30,000,000 ÷ 86,400

≈ 347.2 RPS.

Answer: about 347 requests per second on average.

### Exercise 2: Calculate peak RPS

**Question:** Average traffic is 347 RPS. Assume peak traffic is 4 times average.

**Solution:**

Peak RPS = 347 × 4

= 1,388 RPS.

Answer: about 1,388 requests per second.

### Exercise 3: Split reads and writes

**Question:** A service receives 2,000 requests per second. 80% are reads and 20% are writes. Calculate each rate.

**Solution:**

Read RPS = 2,000 × 0.80 = 1,600.

Write RPS = 2,000 × 0.20 = 400.

Answer: 1,600 reads/second and 400 writes/second.

### Exercise 4: Calculate photo storage

**Question:** 50,000 photos are uploaded each day. Each photo is 4 MB. Estimate storage per day and per year.

**Solution:**

Daily storage = 50,000 × 4 MB

= 200,000 MB

= about 200 GB/day.

Yearly storage = 200 × 365

= about 73,000 GB

= about 73 TB/year.

This excludes replicas, thumbnails, metadata and backups.

### Exercise 5: Calculate bandwidth

**Question:** 500 users download a 2 MB image every second. Estimate bandwidth in Gbit/s.

**Solution:**

Data per second = 500 × 2 MB = 1,000 MB/s.

That is about 1 GB/s.

Convert bytes to bits: 1 × 8 = 8 Gbit/s.

Answer: about 8 Gbit/s.

### Exercise 6: Calculate concurrency

**Question:** A service receives 250 requests per second. Average request time is 0.4 seconds. Estimate average concurrency.

**Solution:**

Concurrency = 250 × 0.4 = 100.

Answer: about 100 requests in progress on average.

### Exercise 7: Estimate database storage

**Question:** A system stores 500,000 records per day. Each record is 2 KB. Estimate raw storage for one year.

**Solution:**

Daily storage = 500,000 × 2 KB = 1,000,000 KB.

Using decimal units, this is about 1 GB/day.

Yearly storage = 1 × 365 = 365 GB.

This is raw data only. Indexes, logs, replicas and backups add more.

### Exercise 8: Estimate server count

**Question:** Peak traffic is 1,200 RPS. One application server safely handles 150 RPS. Estimate the number of servers with no extra headroom first.

**Solution:**

1,200 ÷ 150 = 8 servers.

This is the mathematical minimum based on the test. A real design should add capacity for traffic variation, deployments and server failure.

### Exercise 9: Include target utilization

**Question:** Peak traffic is 1,200 RPS. You want servers to run at no more than 75% of tested capacity. Each server can handle 150 RPS at full tested capacity. How many servers do you plan for?

**Solution:**

Required installed capacity = 1,200 ÷ 0.75

= 1,600 RPS.

Server count = 1,600 ÷ 150

= 10.67.

Round up to 11 servers.

Then test failure scenarios. If you need to survive one server failure while staying below the target utilization, you may need another server.

## 19. What you should be able to do before moving on

- Explain DAU, MAU, request, RPS and QPS.
- Convert daily requests into average RPS.
- Explain why peak traffic differs from average traffic.
- Calculate read and write rates.
- Estimate daily and yearly storage.
- Convert MB/s into Gbit/s.
- Estimate concurrency using request rate and latency.
- Estimate server count using measured safe capacity.
- State assumptions and units clearly.

## 20. Chapter recap

System design estimation is not about guessing a perfect number. It is about making assumptions visible and using simple calculations to understand scale.

Start with users and their activity. Convert activity into requests per second. Estimate peak traffic, reads and writes, storage growth, bandwidth and concurrency. Then use those estimates to identify which parts of the architecture need attention.

**The key habit:** Never choose a complicated technology before you understand the size of the problem it is supposed to solve.
