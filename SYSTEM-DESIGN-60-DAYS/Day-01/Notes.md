# Day 01 — What Is System Design? Learn by Building a URL Shortener

> **Today's goal:** Understand what system design means, learn how to break a big problem into smaller parts, draw your first architecture, and build the idea behind a URL-shortening service.

## 1. First, forget the technical words. What problem are we solving?

Imagine you have a very long web address:

\`https://www.example.com/products/mobile-phones/samsung/galaxy/model-details?campaign=diwali2026\`

You want to share it in a message, but it is too long. You use a URL-shortening website. It gives you something like:

\`https://short.example/aB12x\`

When your friend opens the short link, the website sends them to the original long address.

That is the complete basic idea.

Now ask yourself: what must our software do?

1. Accept a long web address.
2. Create a short code for it.
3. Remember which long address belongs to that code.
4. When someone opens the short link, find the original address.
5. Send the visitor to the original website.

This is already system design: understanding a problem and planning the software pieces needed to solve it.

## 2. What does "system design" mean?

System design means deciding how the different parts of a software application will work together.

Think about a restaurant:
- The customer places an order.
- The waiter records it.
- The kitchen prepares it.
- The cashier handles payment.
- The food reaches the customer.

A software system also has different parts with different jobs.

For our URL shortener:
- The user interface accepts the link.
- The backend receives the request.
- The database remembers the link.
- The backend looks up the original link when someone visits the short link.

The important question is not "Which technology should I use?" The first question is "What must the system do?"

## 3. Understand the requirements before drawing boxes

A common beginner mistake is to immediately say: "Let's use microservices, Redis, Kafka and Kubernetes."

Don't do that.

First understand what the user needs.

### 3.1 Functional requirements: what should the system do?

These are the actual features.

For our URL shortener:

1. A user can submit a long URL.
2. The system returns a short URL.
3. Opening the short URL redirects to the original URL.
4. A user may optionally choose an expiry date.
5. A user may optionally see how many times the link was opened.

These are called **functional requirements**. In simple words: the things the product must do.

### 3.2 Non-functional requirements: how well should it work?

Imagine the service creates links correctly, but each redirect takes 20 seconds. Would you use it? Probably not.

We also care about:
- **Speed:** A redirect should happen quickly.
- **Availability:** The service should work when people need it.
- **Scalability:** It should handle more users as it becomes popular.
- **Reliability:** It should not lose saved links.
- **Security:** It should not become a tool for spreading harmful links.

These are called **non-functional requirements**. They describe the quality of the system.

### 3.3 A useful way to remember

| Requirement type | Simple question | URL shortener example |
|---|---|---|
| Functional | What can a user do? | Create and open a short link |
| Performance | How fast? | Redirect quickly |
| Availability | Is it working? | Users can open links most of the time |
| Scalability | Can it handle growth? | More users and redirects |
| Reliability | Can we trust saved data? | Links are not lost |
| Security | Can it be abused? | Block dangerous URLs |

## 4. Ask questions before choosing a design

In a real interview or project, requirements are often incomplete. Ask questions to understand the expected behavior.

For example:
- Can users choose their own short code?
- Should links expire?
- Do we need click statistics?
- Can anyone create a link, or must users log in?
- How many links will be created every day?
- How many people may open links at the same time?

Why do these questions matter?

If links never expire, we must store them for a long time. If users need click statistics, we need to record visits. If millions of people open links every second, redirects need to be very fast.

**Lesson:** Different requirements can lead to different designs. Never assume details that change the architecture.

## 5. Draw the simplest possible design

Start with only three boxes:

~~~mermaid
flowchart LR
  U["User / Browser"] --> A["Backend application"]
  A --> D[("Database")]
~~~

What does each box do?

**User / Browser:** Sends a request, such as "Please shorten this link."

**Backend application:** Runs the logic. It creates a short code, saves the mapping, and handles redirects.

**Database:** Stores information so it is still available after the backend restarts.

This design is intentionally simple. It is a starting point, not the final design for millions of users.

## 6. Follow one request step by step

Let's create this link:

Original URL: \`https://shop.example.com/phones/galaxy\`

### Step 1: Browser sends a request

The browser sends the long URL to our backend.

~~~http
POST /api/links
Content-Type: application/json

{
  "long_url": "https://shop.example.com/phones/galaxy"
}
~~~

Don't worry about HTTP syntax yet. Read it as: "Backend, please create a short link for this address."

### Step 2: Backend creates a short code

The backend generates a code, for example \`x7Kp2\`.

### Step 3: Backend saves the mapping

The database stores:

| short_code | long_url |
|---|---|
| x7Kp2 | https://shop.example.com/phones/galaxy |

### Step 4: Backend replies to the browser

~~~json
{
  "short_url": "https://short.example/x7Kp2"
}
~~~

### Step 5: Someone opens the short link

The browser requests:

~~~http
GET /x7Kp2
~~~

The backend searches the database for \`x7Kp2\`, finds the original URL, and tells the browser to go there.

~~~mermaid
sequenceDiagram
  participant B as Browser
  participant A as Backend
  participant D as Database
  B->>A: POST long URL
  A->>A: Generate short code x7Kp2
  A->>D: Save x7Kp2 -> original URL
  D-->>A: Saved successfully
  A-->>B: Return short URL
  B->>A: GET /x7Kp2
  A->>D: Find x7Kp2
  D-->>A: Return original URL
  A-->>B: Redirect to original URL
~~~

You have just designed a complete small software system.

## 7. What should the database store?

A first version can use one table called \`links\`.

| Column | Meaning | Example |
|---|---|---|
| id | Unique row number | 101 |
| short_code | Short part of the URL | x7Kp2 |
| long_url | Original address | https://shop.example.com/phones |
| created_at | When link was created | 2026-12-09 |
| expires_at | Optional expiry time | 2027-01-09 |

The \`short_code\` must be unique. Otherwise, two different long URLs could accidentally get the same short code.

A simple SQL table:

~~~sql
CREATE TABLE links (
    id BIGINT PRIMARY KEY,
    short_code VARCHAR(20) NOT NULL UNIQUE,
    long_url TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NULL
);
~~~

Why do we need a unique constraint? Imagine two users create links at the same moment and both receive \`x7Kp2\`. If the database allows duplicates, the backend may not know which original URL to return. The unique constraint protects the data.

## 8. What happens when something goes wrong?

Good system design is not only about the happy path. Think about failures.

### Case A: Database is unavailable

The user submits a link, but the backend cannot save it.

What should happen? The backend should return a clear error. It must not tell the user that the link was created when it was not saved.

### Case B: Short code already exists

The backend tries to save a code that is already used.

What should happen? Generate another code and try again. The database's unique constraint is the final protection.

### Case C: User opens a code that does not exist

Return a "not found" response. Do not redirect to a random page.

### Case D: Link has expired

Check the expiry time before redirecting. Return an expired-link page or a suitable not-found response, depending on product requirements.

### Case E: Someone submits a dangerous URL

Validate the URL and consider abuse detection, malware/phishing checks, reporting, and rate limits. A URL shortener can hide the real destination, so abuse prevention matters.

## 9. How do we create the short code?

There are several possible approaches.

### Option 1: Random code

Generate a random string such as \`aB91xQ\`.

Advantages:
- Easy to understand.
- Does not reveal how many links have been created.

Disadvantages:
- A code can accidentally already exist.
- We must check uniqueness and retry if needed.

### Option 2: Use a database number and convert it

Suppose the database gives a new row the number 125. Convert 125 into a shorter character representation, such as Base62.

Base62 uses:
- 0–9 (10 characters)
- a–z (26 characters)
- A–Z (26 characters)

Total: 62 characters.

For example, the number 125 can be represented using a few Base62 characters. The exact code is less important than the idea: a number can be represented using a larger alphabet, often with fewer characters.

Advantages:
- Unique if IDs are unique.
- No random collision retry for the ID itself.

Disadvantages:
- Sequential IDs may be guessed.
- A single database sequence can become a bottleneck at very high scale.

For a beginner design, start with random codes plus a unique database constraint. Later chapters will explore ID generation in more depth.

## 10. Build a tiny version in Python

This example uses a dictionary instead of a real database so you can understand the logic first.

~~~python
import secrets
import string

links = {}

ALPHABET = string.ascii_letters + string.digits

def create_short_code(length=6):
    return "".join(secrets.choice(ALPHABET) for _ in range(length))

def shorten_url(long_url):
    if not long_url.startswith(("http://", "https://")):
        raise ValueError("URL must start with http:// or https://")

    while True:
        code = create_short_code()
        if code not in links:
            links[code] = long_url
            return f"https://short.example/{code}"

def open_short_url(code):
    return links.get(code)

short_url = shorten_url("https://shop.example.com/phones")
print("Short URL:", short_url)

code = short_url.rsplit("/", 1)[1]
print("Original URL:", open_short_url(code))
~~~

### Understand the code

- \`links = {}\`: This dictionary stores the mapping between short code and original URL.
- \`create_short_code()\`: Creates a random six-character code.
- \`shorten_url()\`: Checks the URL, creates a code, checks that it is unused, and stores the mapping.
- \`open_short_url()\`: Looks up the original URL using the code.

Run it several times. You should see different short codes.

**Important limitation:** This data disappears when the Python program stops. A real service uses a database. Also, the example is for learning; a production service needs stronger URL validation, persistence, abuse prevention, expiry handling, and rate limiting.

## 11. How would this design change with more users?

Imagine the service becomes popular.

- First, 10 people use it.
- Then 10,000 people use it.
- Then millions of people open short links every day.

The backend and database may become busy. We will learn how to handle that in later chapters.

For now, understand the basic growth path:

~~~mermaid
flowchart TD
  A["One backend + one database"] --> B["More powerful server"]
  B --> C["Multiple backend servers"]
  C --> D["Load balancer distributes requests"]
  D --> E["Database improvements and cache"]
~~~

Do not add every technology immediately. Add a component only when you understand which problem it solves.

## 12. How to explain this design in an interview

If an interviewer asks, "Design a URL shortener," do not start by listing technologies.

A clear answer could be:

1. "First, I will clarify the features: create short links, redirect users, and optionally support expiry and analytics."
2. "The main operations are creating a link and opening a short link."
3. "I will start with a backend service and a database that stores short-code-to-long-URL mappings."
4. "When creating a link, the backend generates a unique code and saves it."
5. "When opening a link, the backend looks up the code and redirects the browser."
6. "I will protect code uniqueness with a database constraint."
7. "Then I will discuss what changes when traffic grows, such as caching popular links and adding more backend servers."

This is much clearer than naming ten technologies without explaining why they are needed.

## 13. Practice questions with answers

**Q1. What is system design?**  
It is the process of deciding how software components work together to meet product requirements. It includes the application, database, communication, performance, reliability, and security.

**Q2. What is the difference between functional and non-functional requirements?**  
Functional requirements describe what the system does. Non-functional requirements describe how well it does it. "Create a short link" is functional. "Redirect in under 200 ms for most requests" is a performance requirement.

**Q3. Why do we need a database?**  
The mapping must remain available even after the backend process restarts. A database stores the mapping persistently.

**Q4. Why must short_code be unique?**  
Because one code must point to exactly one original URL. Duplicate codes make redirects ambiguous.

**Q5. Why not use one server forever?**  
One server has limited CPU, memory, network capacity, and failure tolerance. As users grow, it may become slow or unavailable. Later chapters explain ways to add capacity.

**Q6. What happens if a user opens a wrong short code?**  
The backend finds no matching record and returns a not-found response.

## 14. Exercises with solutions

### Exercise 1: Add an expiry date

**Question:** What should happen if a link expires after 30 days?

**Solution:** Store an expiry timestamp with the mapping. During redirect, compare the current time with the expiry time. If the link has expired, do not redirect. A background cleanup task may delete old records later, but correctness must not depend only on cleanup.

### Exercise 2: Prevent duplicate codes

**Question:** Two users generate the same random code. What should the system do?

**Solution:** Put a unique constraint on short_code. If the insert fails because the code already exists, generate a new code and retry a limited number of times. If retries keep failing, return an error and alert on the unusual collision rate.

### Exercise 3: Add click count

**Question:** How can we count how many times a link is opened?

**Solution:** Add a click counter or record click events. For a small system, increment a counter when a redirect happens. At high traffic, writing every click to the main link row may create a hot row; an event queue or analytics store can handle click events separately. The redirect should not wait for slow analytics processing.

### Exercise 4: Explain the complete request

**Question:** A visitor opens \`https://short.example/aB12x\`. What happens?

**Solution:** The browser sends a request to the backend. The backend extracts aB12x, looks it up in the database, checks that the link exists and has not expired, then responds with a redirect to the saved original URL.

## 15. What you should be able to do before moving on

- Explain system design in your own words.
- Separate functional and non-functional requirements.
- Draw the three-box design: user, backend, database.
- Explain the create-link flow and redirect flow.
- Explain why the short code must be unique.
- Write the small Python example without copying it.
- Explain at least three failure cases.

## 16. Chapter recap

System design begins with the problem, not with technology names. First understand what users need. Then identify the information the system must store. Draw the simplest design that works. Follow the request step by step. Finally, ask what happens when traffic grows or something fails.

That is the foundation we will use throughout this book.
