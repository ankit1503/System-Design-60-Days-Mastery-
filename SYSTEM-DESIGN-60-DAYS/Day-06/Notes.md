# Day 06 — What Happens When You Open a Website? DNS, HTTP and HTTPS

> **Today's goal:** Understand what happens after you type a website name into your browser. We will learn how the browser finds the server, how it asks for a page, and how HTTPS protects the conversation.

## 1. Imagine typing a website name

You type:

\`https://shop.example.com/products\`

The browser needs to do a few things:
1. Find the computer that serves this website.
2. Connect to it.
3. Make sure it is really the correct website.
4. Ask for the products page.
5. Receive the response and show it.

Let's understand each step.

## 2. DNS: the Internet's phonebook

You remember a person's name, not their phone number. Your phone contacts help find the number.

DNS does something similar for websites. It helps find the IP address connected to a name.

For example:
- You remember: \`shop.example.com\`
- DNS helps find: an IP address such as \`203.0.113.10\`

The address above is an example address, not a real shop server.

### How does DNS find the answer?

~~~mermaid
flowchart TD
  B["Browser / phone"] --> R["DNS resolver"]
  R --> ROOT["Root DNS"]
  ROOT --> TLD[".com DNS"]
  TLD --> AUTH["Website's authoritative DNS"]
  AUTH --> ANS["IP address answer"]
  ANS --> R
  R --> B
~~~

You do not need to memorize every DNS server. Understand the story:
- Your device asks a DNS resolver.
- If the resolver already knows the answer, it can return it.
- Otherwise, it asks other DNS servers until it finds the answer.
- It remembers the result for some time so it does not need to ask again immediately.

That remembering period is controlled by something called **TTL** (Time To Live).

### Why does DNS use caching?

Imagine every visitor had to ask the full Internet phonebook every time they opened the same website. That would create unnecessary work.

Caching saves the answer for a while.

## 3. HTTP: how the browser asks for a page

After finding the server, the browser needs a language to communicate with it. A very common language is HTTP.

HTTP defines how a request and response look.

A simple request:

~~~http
GET /products HTTP/1.1
Host: shop.example.com
Accept: application/json
~~~

Read it like this:
- GET: I want to read something.
- /products: I want the products page/data.
- Host: I am asking the shop.example.com website.

The server might reply:

~~~http
HTTP/1.1 200 OK
Content-Type: application/json

{"products": ["Phone", "Laptop"]}
~~~

The important parts:
- Status 200 means the request succeeded.
- Content-Type says what kind of data is being returned.
- The body contains the actual result.

## 4. Common HTTP methods

| Method | Simple meaning | Example |
|---|---|---|
| GET | Read something | Get product details |
| POST | Create or submit something | Place an order |
| PUT | Replace a resource | Replace a saved address |
| PATCH | Change part of a resource | Change phone number |
| DELETE | Remove something | Delete a saved item |

The method tells the server what kind of operation the client wants.

## 5. Common HTTP status codes

| Code | Meaning | Example |
|---|---|---|
| 200 | Success | Product details returned |
| 201 | Created | New order created |
| 301 / 302 | Redirect | Page moved to another address |
| 400 | Bad request | Required input is missing |
| 401 | Not authenticated | Login/token is missing or invalid |
| 403 | Not allowed | User does not have permission |
| 404 | Not found | Product ID does not exist |
| 429 | Too many requests | Rate limit reached |
| 500 | Server error | Unexpected backend problem |
| 503 | Service unavailable | Service temporarily cannot handle request |

Remember the difference:
- 401: "I cannot confirm who you are."
- 403: "I know who you are, but you are not allowed to do this."

## 6. HTTPS: how do we protect the conversation?

Imagine you are entering your banking password on a website. You do not want someone on the Wi-Fi network to read it.

HTTPS is HTTP protected by TLS encryption.

TLS helps provide:
- **Privacy:** Other people on the network should not be able to read the protected data.
- **Integrity:** Changes to the data should be detected.
- **Server identity checking:** The browser checks that it is talking to a server with a valid certificate for the website name.

### What is a certificate?

A website certificate is like an identity document for the website. It is issued by a Certificate Authority (CA) that the browser trusts.

The browser checks:
- Is the certificate trusted?
- Does it belong to the website name I opened?
- Is it still valid?

If the checks fail, the browser shows a security warning.

~~~mermaid
sequenceDiagram
  participant B as Browser
  participant S as Website server
  B->>S: Hello, I want a secure connection
  S-->>B: Here are my security details and certificate
  B->>B: Check certificate and agree on encryption keys
  B->>S: Secure connection is ready
  B->>S: Encrypted HTTP request
  S-->>B: Encrypted HTTP response
~~~

You do not need to learn the cryptography mathematics today. Remember that the browser checks the website's identity and then both sides create keys used to protect the data.

## 7. Put everything together

When you open a website, a simplified journey is:

~~~mermaid
flowchart TD
  A["Type website name"] --> B["DNS finds server IP"]
  B --> C["Browser connects to server"]
  C --> D["HTTPS checks identity and creates secure connection"]
  D --> E["Browser sends HTTP request"]
  E --> F["Server processes request"]
  F --> G["Server sends HTTP response"]
  G --> H["Browser displays result"]
~~~

In a real system, the server IP may belong to a CDN or load balancer, not directly to the application.

## 8. Why does a website sometimes open slowly?

Possible reasons:
- DNS took a long time.
- The server is far away.
- The network connection is slow.
- HTTPS setup took time.
- The backend is busy.
- The database query is slow.
- The response contains too much data.

The trick is to find which step is slow instead of saying "Internet is slow."

## 9. HTTP caching: don't download the same thing again and again

Imagine a website logo changes only once a year. It is wasteful to download it every time a user opens a page.

A browser or CDN can save a copy and reuse it. This is called **caching**.

A server can say how long a response can be reused. It can also send a version identifier called an ETag. The browser can ask, "Has this file changed?" If not, the server can say "Not modified" and the browser reuses its saved copy.

Be careful: private account information should not accidentally be saved in a shared cache.

## 10. Try it yourself with curl

\`curl\` is a command-line tool that can make HTTP requests.

~~~bash
# Open a website and show connection details
curl -v https://example.com

# Show only response headers
curl -I https://example.com

# Send a simple JSON request to a test service
curl -X POST https://httpbin.org/post \
  -H "Content-Type: application/json" \
  -d '{"message":"hello"}'
~~~

Observe:
- Which IP address was used?
- Did the TLS connection succeed?
- What HTTP status code came back?
- What response headers did the server send?

Do not put real passwords or access tokens in public examples or shared terminal screenshots.

## 11. Interview questions with simple answers

**Q1. What is DNS?**  
DNS helps find the IP address for a website name.

**Q2. Why do we need HTTP?**  
HTTP defines how a client asks a server for data and how the server replies.

**Q3. What is HTTPS?**  
HTTP protected by TLS. It encrypts data and helps the browser check the server's identity.

**Q4. What is the difference between 401 and 403?**  
401 means authentication is missing or invalid. 403 means the caller is not allowed to perform the action.

**Q5. What is DNS TTL?**  
It tells DNS caches how long an answer can be kept before it should be checked again.

**Q6. Does HTTPS mean the website is safe?**  
No. HTTPS protects the connection and helps verify the website identity. A scam website can still use HTTPS.

## 12. Exercises with answers

### Exercise 1: Website name does not resolve

**Question:** You type a website name and the browser says it cannot find the server.

**Answer:** Check the spelling, DNS settings, resolver response, and whether the website has valid DNS records.

### Exercise 2: Website opens but shows 403

**Answer:** DNS and connection likely worked. The server understood the request but refused access. Check login, permissions, account status, and access rules.

### Exercise 3: Browser shows certificate warning

**Answer:** Do not ignore it. Check the website name, certificate expiry, trust chain, and device clock. Never disable certificate checking as a production solution.

### Exercise 4: A logo is downloaded on every page visit

**Answer:** Add an appropriate cache policy and version the asset URL when the file changes. This lets browsers reuse the saved copy.

## 13. What you should be able to explain

- How DNS helps find a server.
- What HTTP request and response look like.
- What GET and POST mean.
- What common status codes mean.
- What HTTPS protects.
- What a website certificate is.
- Why caching makes websites faster.

## 14. Chapter recap

DNS helps your browser find the server. HTTP defines the request and response. HTTPS protects that conversation and helps verify the website's identity. Caching avoids downloading unchanged data repeatedly.

These ideas are the foundation for understanding APIs, proxies, CDNs, and gateways.
