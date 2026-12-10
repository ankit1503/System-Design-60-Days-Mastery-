# Day 04 — Estimating Traffic, Storage, Bandwidth and Server Capacity

> **Today's goal:** Learn how to estimate the size of a system before building it. We will start with the meaning of every term, understand why the calculation is needed, and then solve a complete example step by step.

## 1. Why do system designers estimate things?

Imagine you are asked to design Instagram for 10 million people.

Before choosing servers or databases, you need to answer some basic questions:

- How many people will open the app every day?
- How many requests will they send?
- How many photos will they upload?
- How much space will those photos need?
- How much data will users download?
- How many requests may arrive at the busiest moment?

Why do these questions matter?

Suppose you build a system that can handle 100 requests per second, but the actual traffic is 10,000 requests per second. The system will struggle.

Or suppose you plan 1 TB of storage, but users upload 100 TB of photos. The storage plan is not enough.

**Estimation** means making a reasonable approximation of the work and resources a system will need.

It is not a perfect prediction. It is a way to make informed design decisions before spending time and money building the system.

## 2. Understand the basic words first

Before doing calculations, learn these terms.

### 2.1 User

A user is a person who uses the application. But not every registered user is active every day.

Example:
- 10 million people have accounts.
- Only 2 million open the app today.

There are 10 million registered users, but 2 million daily active users.

### 2.2 DAU — Daily Active Users

DAU means **Daily Active Users**: the number of distinct users who use the application in one day.

Example:
If 500,000 different people open your app today, DAU = 500,000.

Why do we care? More active users usually mean more requests, more database reads, and more network traffic.

### 2.3 MAU — Monthly Active Users

MAU means **Monthly Active Users**: the number of distinct users who use the application during a month.

A person who opens the app every day is still counted once in that month's distinct-user count.

DAU and MAU are not the same:
- DAU tells us about daily usage.
- MAU tells us about monthly reach.

For capacity estimates, DAU is often useful because servers handle work every day.

### 2.4 Request

A request is one message sent by a client to ask a server to do something.

Examples:
- Load the home page.
- Fetch a user's profile.
- Search for a product.
- Upload a photo.
- Place an order.

One user action on the screen may create several backend requests. Opening a home page might call separate APIs for profile, feed, notifications and recommendations.

So do not assume one app open equals one server request.

### 2.5 RPS and QPS

- **RPS** means Requests Per Second.
- **QPS** means Queries Per Second.

People sometimes use these terms loosely. In an interview, define what you are counting.

For example:
- 500 HTTP requests per second = 500 RPS.
- 200 database queries per second = 200 database QPS.

The important idea: these numbers tell us how much work arrives each second.

### 2.6 Average traffic and peak traffic

**Average traffic** is the average request rate over a period.

**Peak traffic** is the highest or near-highest rate during a busy period.

Imagine a shopping app:
- At 3 AM, only a few people use it.
- At 8 PM, many people use it.
- During a festival sale, even more people arrive together.

If you design only for the daily average, the system may fail during the sale.

### 2.7 Storage

Storage is the amount of space needed to keep data.

Examples:
- User profile: a few KB.
- Order record: perhaps 1–2 KB.
- Photo: several MB.
- Video: hundreds of MB or more.

### 2.8 Bandwidth

Bandwidth is the maximum amount of data a network connection can transfer per unit of time.

Think of a water pipe:
- A wider pipe can carry more water each second.
- A network with more bandwidth can carry more data each second.

Bandwidth is commonly measured in bits per second, such as Mbps or Gbps.

### 2.9 Concurrency

Concurrency means how many requests or tasks are in progress at the same time.

Imagine 100 customers are currently being served or waiting for service. That is similar to 100 concurrent requests.

A request that takes 2 seconds occupies resources longer than a request that takes 20 milliseconds. So concurrency depends on both incoming traffic and how long requests take.

We will calculate it later in this chapter.

## 3. Learn the units before calculating

Mixing units is one of the easiest ways to get a wrong answer.

### 3.1 Time conversion

| Unit | Equivalent |
|---|---:|
| 1 minute | 60 seconds |
| 1 hour | 3,600 seconds |
| 1 day | 86,400 seconds |
| 1 week | 604,800 seconds |
| 30 days | 2,592,000 seconds |
| 1 year (approx.) | 31,536,000 seconds |

Why do we need seconds? Servers receive and process requests continuously, so we often convert daily traffic into requests per second.

### 3.2 Bits and bytes

A **bit** is the smallest unit of digital information: 0 or 1.

A **byte** contains 8 bits.

- b usually means bit.
- B usually means byte.

Examples:
- Mbps = megabits per second.
- MB/s = megabytes per second.

To convert megabytes per second to megabits per second, multiply by 8.

Example:
5 MB/s × 8 = 40 Mbps.

### 3.3 KB, MB, GB and TB

For quick interview estimates, people often use decimal units:

| Unit | Approximate decimal size |
|---|---:|
| 1 KB | 1,000 bytes |
| 1 MB | 1,000 KB |
| 1 GB | 1,000 MB |
| 1 TB | 1,000 GB |

Computers and operating systems may also use binary units:
- 1 KiB = 1,024 bytes.
- 1 MiB = 1,024 KiB.
- 1 GiB = 1,024 MiB.

In interviews, state which convention you use. For rough estimates, decimal units are usually easier.

## 4. Calculate daily requests and average RPS

Now that we understand users and requests, let's calculate traffic.

### Example: a shopping application

Assume:
- 1,000,000 DAU.
- Each active user makes 20 backend requests per day.

**Step 1: Calculate requests per day**

Number of users × requests per user per day

= 1,000,000 × 20

= 20,000,000 requests per day.

**Step 2: Convert one day into seconds**

One day = 24 × 60 × 60 = 86,400 seconds.

**Step 3: Calculate average RPS**

Requests per day ÷ seconds per day

= 20,000,000 ÷ 86,400

≈ 231 requests per second.

So the application receives about 231 requests per second on average.

~~~mermaid
flowchart TD
  A["1 million daily active users"] --> B["20 requests per user per day"]
  B --> C["20 million requests per day"]
  C --> D["Divide by 86,400 seconds"]
  D --> E["About 231 average requests/second"]
~~~

### Important: average is not peak

Suppose requests are not evenly distributed. During a sale, traffic may become 5 times the average.

Peak RPS = Average RPS × Peak factor

= 231 × 5

= 1,155 RPS.

The factor 5 is an assumption, not a universal rule. In a real design, use traffic history, product launch plans, expected campaigns, and load tests.

## 5. Read traffic and write traffic

Not all requests do the same work.

A **read** request gets existing data:
- View product details.
- Read a profile.
- Open an old message.

A **write** request changes or creates data:
- Place an order.
- Send a message.
- Upload a photo.
- Update an address.

The **read/write ratio** tells us how much traffic is reading compared with writing.

Example:
Suppose 90% of requests are reads and 10% are writes.

If total traffic is 1,000 RPS:
- Read traffic = 1,000 × 90% = 900 read RPS.
- Write traffic = 1,000 × 10% = 100 write RPS.

Why does this matter?
- Reads can sometimes be served from caches or read replicas.
- Writes often need stronger coordination to keep data correct.
- A database may handle reads and writes at different rates.

~~~mermaid
flowchart TD
  A["1,000 total requests/second"] --> B["90% reads"]
  A --> C["10% writes"]
  B --> D["900 read requests/second"]
  C --> E["100 write requests/second"]
~~~

Do not assume every system is 90/10. A chat system, analytics pipeline and payment service can have very different traffic patterns.

## 6. Calculate peak traffic with headroom

A system should not be designed to run at 100% capacity all the time.

**Headroom** means extra capacity kept available for unexpected traffic, slow requests, failures, and growth.

Example:
- Expected peak = 1,000 RPS.
- We want to use no more than 70% of the tested safe capacity.

Required tested capacity = 1,000 ÷ 0.70 ≈ 1,429 RPS.

Why divide by 0.70? Because 1,000 requests should represent 70% of the total capacity.

This does not mean every system must use 70%. It is an example assumption. The right headroom depends on traffic spikes, failure tolerance, cost and how quickly new capacity can be added.

## 7. Estimate storage: how much data will we save?

Let's understand storage estimation with a photo application.

Assume:
- 100,000 photos are uploaded each day.
- Each photo is 2 MB on average.

**Step 1: Calculate daily storage**

100,000 × 2 MB = 200,000 MB.

Using decimal units:

200,000 MB ÷ 1,000 = 200 GB per day.

**Step 2: Calculate yearly storage**

200 GB × 365 = 73,000 GB.

73,000 GB ÷ 1,000 = 73 TB per year.

So we need about 73 TB for one year of original photo uploads, before considering extra copies and overhead.

~~~mermaid
flowchart TD
  A["100,000 photos per day"] --> B["2 MB per photo"]
  B --> C["200,000 MB per day"]
  C --> D["200 GB per day"]
  D --> E["Multiply by 365 days"]
  E --> F["73 TB per year"]
~~~

### What is raw storage?

Raw storage is the size of the original data only.

A real system may need more storage for:
- Thumbnails and resized images.
- Replicas (extra copies on other machines).
- Backups.
- Metadata and indexes.
- Temporary uploads.
- Logs.

### What is replication?

Replication means keeping additional copies of data, often on different machines, to improve availability or support more reads.

Suppose you keep 3 copies of the 73 TB data:

73 TB × 3 = 219 TB.

This is a rough storage estimate for those three full copies. Real replication overhead depends on the storage design and whether all data is copied.

### What is backup?

A backup is a separate copy used to recover data after accidental deletion, corruption or another disaster.

A replica is not automatically a backup. If someone accidentally deletes data, that deletion may also reach the replicas. Backups should have recovery and retention policies.

## 8. Estimate database storage

Not every record is a photo. Let's estimate order records.

Assume:
- 1 million orders are created each day.
- Each order record uses 1 KB of data.

Daily raw data:

1,000,000 × 1 KB = 1,000,000 KB ≈ 1 GB/day.

Yearly raw data:

1 GB × 365 = 365 GB/year.

But a database also needs space for:
- Indexes, which help find records quickly.
- Transaction logs, which help recover changes.
- Replicas.
- Extra columns and metadata.
- Backups.

So 365 GB is a starting estimate, not the full disk requirement.

## 9. Estimate bandwidth: how much data travels?

Storage tells us how much data is saved. Bandwidth tells us how much data moves through the network.

Suppose:
- 1,000 users download an image every second.
- Each image is 5 MB.

Data sent every second:

1,000 × 5 MB = 5,000 MB/s = 5 GB/s.

Convert to bits:

5 GB/s × 8 = 40 Gbps.

So the outgoing traffic is about 40 gigabits per second, ignoring protocol overhead.

That is a very large amount of traffic.

### How can we reduce bandwidth?

- Resize images so mobile users do not download huge originals.
- Compress images and videos.
- Use a CDN to serve content closer to users.
- Cache content that does not change often.
- Avoid sending fields or files the client does not need.

## 10. What is a CDN and why does it help?

A CDN (Content Delivery Network) is a group of servers placed in different geographic locations. It stores copies of content such as images, videos, CSS and JavaScript files.

Imagine your main server is in India and a user is in Europe. Downloading every image from India may be slower and use the main server's network.

A CDN may keep a copy closer to the European user.

~~~mermaid
flowchart TD
  U1["User in India"] --> CDN1["Nearby CDN server"]
  U2["User in Europe"] --> CDN2["Nearby CDN server"]
  CDN1 --> O["Origin server"]
  CDN2 --> O
  O --> D["Original content storage"]
~~~

The CDN can serve a cached copy when available. If it does not have the content, it may fetch it from the original server (called the **origin**) and then cache it.

A CDN does not help every kind of data. Private or frequently changing content needs careful cache rules.

## 11. Estimate concurrency: how many requests are in progress?

Now let's connect traffic to the number of requests being handled at the same time.

First, understand the words:
- **Arrival rate:** how many requests arrive each second.
- **Response time:** how long one request takes from start to finish.
- **In progress:** a request has started but has not finished yet.

A request may be:
- Running CPU code.
- Waiting for a database.
- Waiting for another service.
- Waiting for network data.

Even while waiting, it may occupy a connection, memory or other resource.

A useful relationship is:

**Average concurrency = Average requests per second × Average response time in seconds**

### Example

Assume:
- 200 requests arrive each second.
- Each request takes 0.5 seconds on average.

Average concurrency = 200 × 0.5 = 100 requests in progress.

Now imagine the database becomes slow and response time rises to 2 seconds.

Average concurrency = 200 × 2 = 400 requests in progress.

Incoming traffic has not changed, but four times as many requests are now in progress.

This is why slow databases can cause worker pools, memory and connection pools to fill up.

## 12. Estimate server count

Suppose a load test shows that one application server can safely handle 250 requests per second for your actual workload.

Expected peak traffic = 1,000 RPS.

Simple server estimate:

1,000 ÷ 250 = 4 servers.

But using exactly four servers means all four may need to run at their tested limit. We may want spare capacity.

Suppose we want to keep each server at no more than 70% of its tested safe capacity:

Effective capacity per server = 250 × 0.70 = 175 RPS.

Required servers = 1,000 ÷ 175 ≈ 5.72.

Round up: 6 servers.

This is still a simplified estimate. Also consider:
- What if one server fails?
- Does traffic arrive evenly?
- Are requests equally expensive?
- Is the database able to handle the combined traffic?
- Does the test match production behavior?

A good capacity plan includes load testing and failure testing.

## 13. Complete example: estimate a URL shortener

Let's combine the ideas.

Assumptions:
- 10 million daily active users.
- Each user opens 10 short links per day.
- Each user creates 1 short link per day.
- Each saved mapping uses 500 bytes before database overhead.
- Peak traffic is 6 times average.
- 90% of requests are redirects (reads) and 10% are link creations (writes).

### Step 1: Daily requests

Redirect requests:
10 million × 10 = 100 million redirects/day.

Create requests:
10 million × 1 = 10 million creates/day.

Total:
110 million requests/day.

### Step 2: Average RPS

110,000,000 ÷ 86,400 ≈ 1,273 RPS.

### Step 3: Peak RPS

1,273 × 6 ≈ 7,638 RPS.

### Step 4: Read and write traffic

Using the actual operation counts:
- Redirect reads = 100 million/day.
- Link creations = 10 million/day.

Average redirect RPS:
100,000,000 ÷ 86,400 ≈ 1,157 RPS.

Average create RPS:
10,000,000 ÷ 86,400 ≈ 116 RPS.

### Step 5: Storage growth

10 million new links/day × 500 bytes = 5 billion bytes/day.

Using decimal units:
5 billion bytes ≈ 5 GB/day.

Yearly raw mapping data:
5 GB × 365 = 1,825 GB ≈ 1.825 TB/year.

Indexes, replication, backups and metadata add more.

### Step 6: Why these numbers matter

This system has many more redirects than creations. That suggests:
- Redirect lookup speed matters a lot.
- A cache may help for popular short links.
- The database must handle new link writes correctly.
- Peak traffic must be tested, not just average traffic.

~~~mermaid
flowchart TD
  A["10 million DAU"] --> B["10 redirects + 1 creation per user"]
  B --> C["110 million requests/day"]
  C --> D["1,273 average RPS"]
  D --> E["7,638 peak RPS at 6x"]
  B --> F["10 million new mappings/day"]
  F --> G["About 5 GB raw storage/day"]
~~~

## 14. A small Python calculator

Use this code to experiment with your own assumptions.

~~~python
SECONDS_PER_DAY = 24 * 60 * 60

def estimate_traffic(daily_users, requests_per_user, peak_factor):
    daily_requests = daily_users * requests_per_user
    average_rps = daily_requests / SECONDS_PER_DAY
    peak_rps = average_rps * peak_factor
    return daily_requests, average_rps, peak_rps

def estimate_storage(records_per_day, bytes_per_record, days):
    daily_bytes = records_per_day * bytes_per_record
    total_bytes = daily_bytes * days
    return daily_bytes, total_bytes

daily, average, peak = estimate_traffic(
    daily_users=1_000_000,
    requests_per_user=20,
    peak_factor=5
)

print("Requests per day:", daily)
print("Average RPS:", round(average, 2))
print("Peak RPS:", round(peak, 2))

daily_bytes, yearly_bytes = estimate_storage(
    records_per_day=100_000,
    bytes_per_record=2_000_000,
    days=365
)

print("Daily storage in GB:", daily_bytes / 1_000_000_000)
print("Yearly storage in TB:", yearly_bytes / 1_000_000_000_000)
~~~

Try changing:
- Daily active users.
- Requests per user.
- Peak factor.
- File size.
- Number of records created per day.

Observe how the output changes.

## 15. Common estimation mistakes

1. **Using registered users instead of active users.** Not every registered user is active each day.
2. **Assuming one screen equals one request.** One screen can trigger many API calls.
3. **Using average traffic as peak traffic.** Busy periods can be much higher.
4. **Mixing bits and bytes.** Remember 1 byte = 8 bits.
5. **Forgetting indexes and replicas.** Raw data is not the full database size.
6. **Treating replicas as backups.** Replicas may also copy accidental deletions.
7. **Assuming all requests cost the same.** Searching, uploading and reading a small profile have different costs.
8. **Assuming all servers have the same capacity.** Measure the real workload.
9. **Ignoring failure capacity.** The design may need to continue if one server or zone fails.
10. **Presenting assumptions as facts.** Clearly say which values are assumptions.

## 16. Interview questions with detailed answers

**Q1. What is DAU?**  
Daily Active Users: the number of distinct people who use the application in one day. We use it to estimate daily workload.

**Q2. What is the difference between RPS and QPS?**  
RPS usually counts incoming requests per second. QPS usually counts queries per second, often database queries. Always clarify what is being counted.

**Q3. How do you calculate average RPS from daily users?**  
Multiply daily active users by requests per user per day. Divide the result by 86,400 seconds.

**Q4. Why do we estimate peak RPS?**  
Traffic is uneven. A service must handle busy periods such as sales, events or product launches.

**Q5. What is a read/write ratio?**  
It describes how much of the workload reads existing data compared with changing or creating data. It helps us reason about database design and caching.

**Q6. How do you estimate storage?**  
Multiply the number of records created by the average size of each record, then multiply by the retention period. Add room for indexes, replicas, backups and metadata.

**Q7. What is the difference between storage and bandwidth?**  
Storage is how much data is kept. Bandwidth is how much data can travel through a network per unit of time.

**Q8. Why do we multiply by 8 when converting MB/s to Mbps?**  
Because one byte contains eight bits.

**Q9. How do you estimate concurrency?**  
Multiply the average request arrival rate by average time spent in the system, using seconds for time.

**Q10. How do you estimate the number of application servers?**  
Measure how many requests one server can safely handle for the real workload. Divide expected peak traffic by safe per-server capacity and round up. Add capacity for failures and headroom.

## 17. Exercises with complete solutions

### Exercise 1: Calculate average RPS

An application has 2 million DAU. Each active user makes 10 backend requests per day.

**Solution:**

Daily requests = 2,000,000 × 10 = 20,000,000.

Average RPS = 20,000,000 ÷ 86,400 ≈ 231.5 RPS.

### Exercise 2: Calculate peak RPS

Average traffic is 231.5 RPS. Assume peak traffic is 4 times average.

**Solution:**

Peak RPS = 231.5 × 4 = 926 RPS approximately.

### Exercise 3: Calculate photo storage

50,000 photos are uploaded each day. Each photo is 4 MB. Estimate storage for 30 days.

**Solution:**

Daily storage = 50,000 × 4 MB = 200,000 MB = 200 GB.

30-day storage = 200 × 30 = 6,000 GB = 6 TB.

This is raw original-photo storage. Thumbnails, replicas and backups add more.

### Exercise 4: Calculate bandwidth

A service sends 200 images per second. Each image is 2 MB. Estimate bandwidth in Mbps.

**Solution:**

Data per second = 200 × 2 MB = 400 MB/s.

Convert bytes to bits: 400 × 8 = 3,200 Mbps = 3.2 Gbps.

This ignores protocol overhead.

### Exercise 5: Calculate concurrency

A service receives 500 requests per second. Average response time is 0.2 seconds.

**Solution:**

Average concurrency = 500 × 0.2 = 100 requests in progress.

### Exercise 6: Estimate server count

Peak traffic is 1,200 RPS. One server safely handles 200 RPS. We want to use no more than 80% of that capacity.

**Solution:**

Effective capacity per server = 200 × 0.8 = 160 RPS.

Server count = 1,200 ÷ 160 = 7.5.

Round up to 8 servers. If the service must survive one server failure without exceeding the target utilization, plan for at least 9 under this simplified model.

### Exercise 7: Estimate database growth

A system creates 500,000 order records each day. Each raw record is 2 KB. Estimate raw data for one year.

**Solution:**

Daily storage = 500,000 × 2 KB = 1,000,000 KB ≈ 1 GB/day.

Yearly storage = 1 GB × 365 = about 365 GB.

Add indexes, logs, replicas and backups for a real capacity plan.

## 18. What you should be able to do before moving on

- Explain DAU and MAU.
- Explain what one backend request means.
- Calculate daily requests and average RPS.
- Explain why peak RPS is different from average RPS.
- Calculate read and write traffic.
- Estimate raw storage growth.
- Explain replication and backups.
- Calculate bandwidth and convert MB/s to Mbps.
- Calculate average concurrency.
- Estimate server count using measured capacity and headroom.

## 19. Chapter recap

System design estimates begin with clear assumptions. Count active users, estimate how many requests each user makes, and convert daily work into requests per second. Separate reads from writes. Estimate peak traffic rather than relying only on averages. Calculate storage from record count and record size. Calculate bandwidth from data transferred per second. Use latency and arrival rate to estimate concurrency. Finally, use measured server capacity to estimate how many machines are needed.

The goal is not to guess a perfect number. The goal is to make every assumption visible, keep units correct, and use the estimate to guide the architecture.
