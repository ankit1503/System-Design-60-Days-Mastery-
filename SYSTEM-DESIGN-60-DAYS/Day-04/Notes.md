# Day 04 — Simple System Design Maths: How Much Traffic and Storage Do We Need?

> **Today's goal:** Learn a few simple calculations that help us choose servers, databases, and storage. You do not need advanced mathematics. You need clear assumptions and correct units.

## 1. Why do we calculate before building?

Imagine you are building a photo-sharing app.

Would you store 1,000 photos or 1 billion photos on the same small server? Obviously not.

Before choosing a design, we need rough answers:
- How many people will use the app?
- How many requests will they make?
- How much data will we save?
- How much network traffic will we send?
- How many requests may arrive at the busiest time?

These calculations are called **back-of-the-envelope estimates**. They are quick estimates, not exact predictions.

## 2. Remember these time conversions

| Time | Seconds |
|---|---:|
| 1 minute | 60 |
| 1 hour | 3,600 |
| 1 day | 86,400 |
| 1 week | 604,800 |
| 30 days | 2,592,000 |

We use these because traffic is often given per day, but servers handle requests every second.

## 3. Calculate requests per second

QPS means queries per second. RPS means requests per second. In many interview examples, both are used to describe request rate.

### Example: a shopping app

Assume:
- 1 million daily active users.
- Each user makes 20 requests per day.

Total requests per day:

1,000,000 × 20 = 20,000,000 requests/day.

There are 86,400 seconds in a day.

Average requests per second:

20,000,000 ÷ 86,400 ≈ 231 requests/second.

So the average is about 231 requests per second.

### Why average traffic is not enough

People do not use an app evenly throughout the day. Traffic may be much higher during lunch, evenings, or a sale.

If peak traffic is 5 times the average:

231 × 5 = 1,155 requests/second.

We should design and test for expected peak traffic, not only the daily average.

~~~mermaid
flowchart TD
  A["1 million daily users"] --> B["20 requests per user"]
  B --> C["20 million requests/day"]
  C --> D["Divide by 86,400 seconds"]
  D --> E["231 average requests/second"]
  E --> F["Multiply by peak factor 5"]
  F --> G["About 1,155 peak requests/second"]
~~~

## 4. Estimate storage

Suppose our photo app has:
- 100,000 new photos uploaded every day.
- Average photo size is 2 MB.

Daily storage:

100,000 × 2 MB = 200,000 MB = about 200 GB/day using decimal units.

For one year:

200 GB × 365 = 73,000 GB = about 73 TB/year.

This is only the original photo data. Real systems may need extra storage for:
- Smaller versions (thumbnails).
- Backups.
- Replicas.
- Metadata.
- Temporary uploads.
- Logs and analytics.

If we keep three copies, a rough storage requirement for the original data alone becomes:

73 TB × 3 = 219 TB/year.

Do not multiply by three unless the design actually keeps three full copies. State the assumption.

## 5. Estimate bandwidth

Bandwidth tells us how much data must travel through the network.

Suppose:
- 1,000 users download a 5 MB image every second.

Data sent per second:

1,000 × 5 MB = 5,000 MB/s = 5 GB/s.

Convert bytes to bits: 1 byte = 8 bits.

5 GB/s × 8 = about 40 Gbit/s.

That is a very large network requirement. A CDN or image resizing may help reduce traffic to the main servers.

## 6. Estimate concurrent users or requests

Use the relationship from Day 03:

**Average requests in progress = Requests per second × Average request time**

Example:
- 500 requests per second.
- Average request time = 0.2 seconds.

Concurrency = 500 × 0.2 = 100 requests in progress on average.

If the request time becomes 1 second:

500 × 1 = 500 requests in progress.

This helps us understand how many requests may occupy server workers or database connections.

## 7. Estimate database size

Suppose an order record and its basic metadata take about 1 KB.

- 1 million new orders per day.
- 1 KB per order.

Daily data = 1,000,000 KB, roughly 1 GB/day using decimal units.

For one year = roughly 365 GB.

But a real database also stores indexes, transaction logs, replicas, and other fields. The actual disk requirement will be higher. Estimate each part separately when the design needs more accuracy.

## 8. A complete mini example: design estimates for a URL shortener

Assume:
- 10 million new short links each month.
- Each saved mapping takes about 500 bytes before database overhead.
- 100 million redirects per month.

### Storage

10 million × 500 bytes = 5,000,000,000 bytes = about 5 GB per month.

For 12 months:

5 GB × 12 = about 60 GB of raw mapping data.

Indexes, backups, and replicas increase this.

### Average redirects per second

100 million redirects ÷ 2,592,000 seconds/month ≈ 39 redirects/second.

If peak traffic is 10 times average:

39 × 10 = about 390 redirects/second.

The service should be tested around the expected peak and with extra headroom.

## 9. Use estimates to make design choices

| Estimate result | Design question |
|---|---|
| High request rate | How many application servers are needed? |
| Large storage growth | Do we need object storage or data retention rules? |
| High image/video bandwidth | Can a CDN reduce origin traffic? |
| Many concurrent requests | Are worker and connection limits sufficient? |
| Very high database writes | Do we need partitioning or a different write strategy? |

An estimate does not automatically tell you which technology to use. It tells you which problem deserves investigation.

## 10. Common mistakes

1. Forgetting to divide daily requests by 86,400 to get requests per second.
2. Mixing MB and Mb. MB is megabytes; Mb is megabits. There are 8 bits in a byte.
3. Designing only for average traffic and ignoring peak traffic.
4. Forgetting replicas, backups, and indexes in storage estimates.
5. Treating estimates as exact numbers.
6. Giving a number without explaining the assumption.

## 11. Interview questions with answers

**Q1. Why do we estimate QPS?**  
To understand how much request traffic the service may receive and to plan application and database capacity.

**Q2. Why multiply average QPS by a peak factor?**  
Traffic is not evenly spread. Peak periods may be several times busier than the daily average.

**Q3. What is the difference between MB and Mb?**  
MB is megabytes and Mb is megabits. One byte contains eight bits.

**Q4. Why is raw data size not the full database size?**  
The database also stores indexes, metadata, logs, replicas, and backups.

**Q5. What does concurrency estimate tell us?**  
How many requests may be in progress at the same time, based on arrival rate and time spent per request.

## 12. Exercises with solutions

### Exercise 1: Calculate average QPS

**Question:** An app has 2 million daily users. Each makes 10 requests per day.

**Solution:** 2,000,000 × 10 = 20 million requests/day. Divide by 86,400: about 231 requests/second.

### Exercise 2: Calculate peak QPS

**Question:** Average traffic is 231 requests/second. Peak is 4 times average.

**Solution:** 231 × 4 = 924 requests/second.

### Exercise 3: Calculate storage

**Question:** 50,000 files are uploaded each day. Each is 4 MB. How much raw data is added daily?

**Solution:** 50,000 × 4 MB = 200,000 MB = about 200 GB/day.

### Exercise 4: Calculate concurrency

**Question:** 300 requests arrive each second. Average latency is 0.4 seconds.

**Solution:** 300 × 0.4 = 120 requests in progress on average.

## 13. What you should be able to do

- Convert daily traffic into requests per second.
- Estimate peak traffic using an explained assumption.
- Estimate storage growth over a month or year.
- Convert megabytes per second into megabits per second.
- Estimate average concurrency.
- Explain why real storage is larger than raw data size.

## 14. Chapter recap

System design interviews do not expect perfect predictions. They expect sensible assumptions, clear calculations, and correct units. Estimate traffic, storage, bandwidth, and concurrency. Then use the results to decide which parts of the architecture need more capacity or a different design.
