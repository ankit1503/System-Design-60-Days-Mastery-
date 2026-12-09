# Day 03 — Why Websites Become Slow: Latency, Traffic and Capacity

> **Today's goal:** Understand what "fast" means, why a website slows down when many people use it, how to measure performance, and how to find the part that is causing the delay.

## 1. A simple example

You open a food-delivery app and tap **Place order**.

- Sometimes the app responds in half a second.
- Sometimes it takes 5 seconds.
- During a big sale, it may keep spinning and eventually show an error.

The app may be doing the same job, but the number of users and the amount of work have changed.

To design a good system, we need to understand three basic things:

1. How long does one request take?
2. How many requests can the system handle?
3. How many requests are happening at the same time?

## 2. Latency: how long does one request take?

**Latency** means the time between sending a request and receiving the result.

Example:
- You tap "Show my profile" at 10:00:00.000.
- The profile appears at 10:00:00.250.
- The latency is 250 milliseconds (ms).

1 second = 1,000 milliseconds.

Lower latency usually means a faster experience.

### Where does the time go?

A request may spend time in several places:

~~~mermaid
flowchart LR
  A["Request sent"] --> B["Network travel"]
  B --> C["Backend processing"]
  C --> D["Database query"]
  D --> E["Response travel"]
  E --> F["User sees result"]
~~~

For example:
- Network: 40 ms.
- Backend work: 30 ms.
- Database: 100 ms.
- Response travel and other work: 30 ms.

Total = 200 ms.

If the request takes 2 seconds, we should find which step is consuming the time.

## 3. Average latency can hide a bad experience

Imagine 100 users open a page.

- 95 users get the page in 100 ms.
- 5 users wait 3 seconds.

The average may look acceptable, but those five users have a poor experience.

This is why engineers look at percentiles.

### Percentiles in simple words

- **p50:** Half of requests finish at or below this time. It is the middle request.
- **p95:** 95 out of 100 requests finish at or below this time. The slowest 5% take longer.
- **p99:** 99 out of 100 requests finish at or below this time. The slowest 1% take longer.

Example:

| Measurement | Time |
|---|---:|
| p50 | 100 ms |
| p95 | 400 ms |
| p99 | 2,000 ms |

This tells us that most requests are fast, but a small group is very slow.

~~~mermaid
flowchart LR
  A["100 requests"] --> B["50 finish by 100 ms"]
  A --> C["95 finish by 400 ms"]
  A --> D["99 finish by 2,000 ms"]
  D --> E["1% take even longer"]
~~~

For a real service, calculate percentiles from request measurements over a defined time window. Do not calculate p99 by averaging p99 values from separate servers.

## 4. Throughput: how much work can we finish?

**Throughput** means how many requests or operations the system completes in a period of time.

Example:
- A server completes 100 requests every second.
- Its throughput is 100 requests per second.

You may also see **QPS**, which means queries per second, or **RPS**, which means requests per second. The exact meaning depends on what is being counted.

Latency and throughput are different:

- Latency asks: "How long did this request take?"
- Throughput asks: "How many requests did we finish each second?"

A system can have high throughput but still have high latency if requests wait in a long queue.

## 5. Concurrency: how many requests are in progress together?

Imagine one restaurant has 20 tables. At one moment, 20 groups may be eating. That is similar to concurrency: how many tasks are in progress at the same time.

For a web service, 500 requests may be waiting for database responses or processing at once.

Concurrency is not the same as requests per second. A request that takes 2 seconds occupies resources longer than a request that takes 20 milliseconds.

## 6. A useful relationship: Little's Law

A simple relationship helps connect traffic, time and concurrency:

**Average work in progress = Arrival rate × Average time in the system**

In system design, a common form is:

**Concurrency = Requests per second × Average latency in seconds**

Example:
- 100 requests arrive each second.
- Each request takes 0.5 seconds on average.

Average concurrency = 100 × 0.5 = 50 requests.

If average latency increases to 2 seconds:

Concurrency = 100 × 2 = 200 requests.

The system now has about four times as many requests in progress, even though the arrival rate has not changed.

This is why slow dependencies can cause a service to run out of worker threads or connections.

## 7. Why does a website become slow when traffic increases?

Imagine a small road with one lane. At first, 10 cars pass easily. Then 1,000 cars arrive. Cars begin waiting in a queue.

A server behaves similarly.

~~~mermaid
flowchart TD
  U["More incoming requests"] --> Q["Requests wait in a queue"]
  Q --> S["Server processes requests"]
  S --> D["Database / other dependency"]
  D --> R["Responses return"]
  Q --> X["Queue becomes too long"]
  X --> Y["High latency and timeouts"]
~~~

A system may become slow because:
- CPU is busy.
- Memory is full.
- Too many requests are waiting.
- Database queries are slow.
- The database has too few connections.
- Network calls are slow.
- A third-party service is not responding.

The busiest or slowest part is called a **bottleneck**. Fixing a part that is not the bottleneck may not improve the system.

## 8. Find the bottleneck with an example

Suppose a product page request takes 1,000 ms:

| Step | Time |
|---|---:|
| Network and gateway | 50 ms |
| Backend processing | 100 ms |
| Database query | 750 ms |
| Other work | 100 ms |
| Total | 1,000 ms |

The database query uses 750 ms. It is the biggest delay.

Possible actions:
- Check whether the query uses an index.
- Avoid fetching unnecessary columns or rows.
- Check whether the database is overloaded.
- Cache frequently requested data if it is safe to cache.
- Reduce repeated database calls.

Adding more backend servers may not help because they all wait for the same slow database.

## 9. Availability: is the service working?

**Availability** means the service is ready to be used when people need it.

If a service is unavailable, users cannot complete their tasks.

Availability is often expressed as a percentage over a period.

| Availability | Approximate downtime per 30-day month |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes |
| 99.99% | 4 minutes 19 seconds |

These are approximate figures. The exact downtime depends on the measurement window and how the service defines a successful request.

Higher availability usually costs more. You may need extra servers, database replicas, multiple zones, monitoring, and tested recovery plans.

## 10. Reliability: does it keep working correctly?

Availability and reliability are related, but not identical.

Imagine a banking app opens successfully but shows the wrong account balance. The app is available, but it is not behaving reliably.

Reliability means the system continues to behave correctly, including during failures.

Examples:
- A payment should not be charged twice because the client retried.
- An order should not disappear after a successful response.
- A user should not see another user's private information.
- A failed server should not corrupt shared data.

## 11. How to improve performance

Do not randomly add technologies. First measure and find the delay.

| Problem | Possible improvement |
|---|---|
| CPU is too busy | Optimize code or add application servers |
| Database query is slow | Improve query, index, data model |
| Same data read repeatedly | Add a suitable cache |
| Too many network calls | Combine calls or reuse connections |
| Huge response | Return only needed fields, paginate |
| Long queue | Limit incoming work, add capacity, reduce processing time |
| Third-party service is slow | Timeout, fallback, asynchronous work where suitable |

A cache stores a copy of data so the system can read it quickly without asking the original database every time. We will study caching later.

## 12. Practical example: calculate concurrency

Suppose:
- The service receives 200 requests every second.
- Average response time is 0.25 seconds.

Average concurrency = 200 × 0.25 = 50.

Now the database becomes slow and response time rises to 1.5 seconds.

Average concurrency = 200 × 1.5 = 300.

The incoming traffic is unchanged, but six times as many requests are now in progress. This can increase memory use and connection pressure.

## 13. How to measure a service

Useful measurements include:

- Request count: how many requests arrive?
- Error rate: how many fail?
- Latency: how long do requests take?
- CPU and memory: how busy is the server?
- Queue length: how much work is waiting?
- Database time: how long do database calls take?
- Connection count: how many connections are open?

A dashboard should show these over time. Looking at one number without a time range can be misleading.

## 14. Interview questions with answers

**Q1. What is latency?**  
The time taken for one request or operation to complete.

**Q2. What is throughput?**  
The amount of work completed per unit of time, such as requests per second.

**Q3. What is concurrency?**  
The number of requests or tasks that are in progress at the same time.

**Q4. Why is p99 useful?**  
It helps us understand the slowest part of the user experience. Average latency can hide a small number of very slow requests.

**Q5. What is a bottleneck?**  
The part of the system that limits overall performance. For example, a slow database query may limit the whole website.

**Q6. If we add more backend servers, will the website always become faster?**  
No. If the database is already overloaded, more backend servers may send it even more requests and make the problem worse.

**Q7. What is the difference between availability and reliability?**  
Availability asks whether the service can be used. Reliability asks whether it continues to behave correctly and consistently.

## 15. Exercises with solutions

### Exercise 1: Calculate concurrency

**Question:** A service receives 80 requests per second. Average latency is 0.5 seconds. What is average concurrency?

**Solution:** 80 × 0.5 = 40 requests in progress on average.

### Exercise 2: Find the slow part

**Question:** A request takes 900 ms. Network takes 50 ms, backend takes 100 ms, and database takes 750 ms. What should you investigate first?

**Solution:** Investigate the database query and database health first because it accounts for most of the time. Check query plan, indexes, locks, and connection pool.

### Exercise 3: Why can average latency mislead?

**Solution:** A small number of requests may be extremely slow even when most are fast. p95 and p99 reveal this tail of slow requests.

### Exercise 4: Traffic stays the same, but latency increases

**Question:** Why might the server suddenly have more requests in progress?

**Solution:** Using concurrency = arrival rate × average latency, if the arrival rate stays constant but requests take longer, more requests remain in progress at the same time.

## 16. What you should be able to explain

- Latency versus throughput.
- Throughput versus concurrency.
- p50, p95 and p99.
- Why queues form.
- What a bottleneck is.
- Availability versus reliability.
- How to calculate average concurrency.

## 17. Chapter recap

A fast system does not only need quick code. It needs enough capacity, fast dependencies, and controlled queues. Measure request time, request volume, errors, and resource use. Find the slowest part before changing the architecture. This is how engineers improve systems using evidence rather than guesses.
