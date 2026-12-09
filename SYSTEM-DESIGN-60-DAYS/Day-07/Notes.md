# Day 07 — How Do Applications Talk to a Backend? API Design Made Simple

> **Today's goal:** Understand what an API is, how to design clear requests and responses, how REST, GraphQL and gRPC differ, and how to avoid common mistakes such as duplicate payments.

## 1. Imagine ordering food in a restaurant

You do not walk into the kitchen and change the cooking equipment yourself. You tell the waiter what you want. The waiter passes the order to the kitchen and brings the result back.

An API works in a similar way.

A mobile app asks a backend to do something. The backend processes the request and sends a response.

~~~mermaid
flowchart LR
  A["Mobile app"] -->|"API request"| B["Backend"]
  B --> C["Database / other services"]
  C --> B
  B -->|"API response"| A
~~~

API stands for **Application Programming Interface**. It is a set of rules that lets two software components communicate.

For example, a shopping app may use APIs to:
- Show products.
- Log in.
- Add an item to the cart.
- Place an order.
- Check delivery status.

## 2. What makes a good API?

Imagine an app sends this request:

~~~http
GET /products/123
~~~

It is asking for product number 123.

The backend might reply:

~~~json
{
  "id": "123",
  "name": "Wireless Headphones",
  "price": 2499,
  "currency": "INR"
}
~~~

A good API should make these things clear:
- What URL should the app call?
- What information must it send?
- What information will it receive?
- What happens if something goes wrong?
- Does the user need to log in?
- Is the user allowed to access this information?

The API is a promise between the app and the backend. If the backend changes that promise unexpectedly, older app versions may stop working.

## 3. REST: use URLs to represent things

REST is a common way to design APIs using HTTP.

Think of your application as a collection of things:
- Users.
- Products.
- Orders.
- Payments.

These things are called **resources**.

A simple REST API may look like this:

| What you want | API request |
|---|---|
| See all products | GET /products |
| See one product | GET /products/123 |
| Create an order | POST /orders |
| Update an address | PATCH /users/7 |
| Delete a saved item | DELETE /saved-items/55 |

Notice that the URL names the thing, and the HTTP method tells us what we want to do.

## 4. Understand GET, POST, PUT, PATCH and DELETE

- GET: Read information.
- POST: Create something or submit an operation.
- PUT: Replace a resource.
- PATCH: Change part of a resource.
- DELETE: Remove a resource.

Example: You want to change only your phone number. PATCH is a natural choice because you are changing only one part of your profile.

## 5. What happens when an API request fails?

A good API should return a clear status code.

| Code | Meaning | Example |
|---|---|---|
| 200 | Everything worked | Product returned |
| 201 | Something was created | Order created |
| 400 | Request is not valid | Quantity is missing |
| 401 | Login/authentication problem | Token is invalid |
| 403 | Not allowed | You cannot view another user's order |
| 404 | Not found | Product does not exist |
| 409 | Conflict | Product is no longer available |
| 429 | Too many requests | Rate limit reached |
| 500 | Unexpected server problem | Backend bug |
| 503 | Service temporarily unavailable | Service is overloaded |

Do not return a successful response if the operation did not actually succeed.

## 6. A real example: create an order

The app sends:

~~~http
POST /orders
Content-Type: application/json

{
  "product_id": "phone-1",
  "quantity": 1,
  "address_id": "home-7"
}
~~~

The backend should:
1. Check who is making the request.
2. Check that the product exists.
3. Check that the quantity is valid.
4. Check stock availability.
5. Calculate the price using trusted server-side data.
6. Create the order.
7. Return the order ID and status.

The app should not be allowed to decide the final product price or mark an order as paid. The backend must verify those facts.

~~~mermaid
sequenceDiagram
  participant App as Shopping app
  participant API as Order API
  participant DB as Database
  App->>API: Create order request
  API->>API: Check login and input
  API->>DB: Check product and stock
  DB-->>API: Product available
  API->>DB: Save order
  DB-->>API: Order saved
  API-->>App: 201 Created + order ID
~~~

## 7. A very important problem: duplicate requests

Imagine you tap **Pay Now**. The app sends a request. The bank processes the payment, but the response gets lost because the network disconnects.

The app does not know whether the payment succeeded. You tap Pay Now again.

Without protection, the system might charge you twice.

### Idempotency: make a repeated request safe

A common solution is an **idempotency key**.

The app creates a unique key for one logical payment attempt and sends it with the request. If the same request is repeated with the same key, the backend returns the earlier result instead of creating a second payment.

~~~mermaid
sequenceDiagram
  participant App as Mobile app
  participant API as Payment API
  participant DB as Database
  App->>API: Pay request + key K123
  API->>DB: Save key and payment result
  DB-->>API: Payment recorded
  API-->>App: Payment successful
  Note over App: Response is lost
  App->>API: Retry with same key K123
  API->>DB: Look up key K123
  DB-->>API: Existing result
  API-->>App: Return same payment result
~~~

The key must be stored safely by the backend. It should be tied to the caller and request details. Reusing the same key with a different payment request should be rejected.

## 8. Pagination: do not send a million records at once

Imagine the app has 2 million orders. It would be wasteful to return all orders in one response.

Instead, return a small page:

\`GET /orders?limit=20\`

The response can contain 20 orders and a next-page token.

~~~mermaid
flowchart TD
  A["App asks for first 20 orders"] --> B["Backend returns 20 orders"]
  B --> C["Backend returns next-page token"]
  C --> D["App asks for next page"]
  D --> E["Backend returns next 20 orders"]
~~~

Two common methods:
- **Offset:** Ask for records starting from a position, such as offset 40.
- **Cursor:** Ask for records after a saved position. This is often better for large feeds that keep changing.

## 9. REST, GraphQL and gRPC: three ways to communicate

You do not need to use all three in every project.

### REST

The app asks for a resource using HTTP methods and URLs.

Example: \`GET /products/123\`.

Good when:
- You have clear resources.
- You want a simple public API.
- Standard HTTP tools and caching are useful.

### GraphQL

The app asks for exactly the fields it wants.

Example:

~~~graphql
query {
  product(id: "123") {
    name
    price
  }
}
~~~

Good when:
- A screen needs information from many related resources.
- Different clients need different fields.
- You want a typed data schema.

But a badly written GraphQL query can make too many database calls. The backend must limit expensive queries and check permissions.

### gRPC

Services call named methods using a defined data format, commonly Protocol Buffers.

A simplified example:

~~~protobuf
service ProductService {
  rpc GetProduct(GetProductRequest) returns (Product);
}
~~~

Good when:
- Backend services talk to each other.
- You want strongly defined request/response types.
- You need streaming communication.

| REST | GraphQL | gRPC |
|---|---|---|
| Resource URLs | Client chooses fields | Calls a named method |
| Commonly JSON | Commonly JSON | Commonly Protocol Buffers |
| Great general-purpose API | Flexible data fetching | Strong internal service communication |

## 10. A tiny API you can run

Install FastAPI:

~~~bash
pip install fastapi uvicorn
~~~

Create \`app.py\`:

~~~python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
from uuid import uuid4

app = FastAPI()

orders = {}

class NewOrder(BaseModel):
    product_id: str
    quantity: int = Field(ge=1, le=10)

@app.post("/orders", status_code=201)
def create_order(request: NewOrder):
    order_id = str(uuid4())

    order = {
        "id": order_id,
        "product_id": request.product_id,
        "quantity": request.quantity,
        "status": "CREATED"
    }

    orders[order_id] = order
    return order

@app.get("/orders/{order_id}")
def get_order(order_id: str):
    if order_id not in orders:
        raise HTTPException(status_code=404, detail="Order not found")

    return orders[order_id]
~~~

Run it:

~~~bash
uvicorn app:app --reload
~~~

Open \`http://127.0.0.1:8000/docs\` in your browser. You can try creating and reading orders.

### Understand the code

- \`FastAPI()\`: Creates the API application.
- \`@app.post("/orders")\`: Runs this function when a POST request comes to /orders.
- \`NewOrder\`: Describes the data the client must send.
- \`Field(ge=1, le=10)\`: Quantity must be between 1 and 10.
- \`uuid4()\`: Creates a unique order ID.
- \`@app.get(...)\`: Reads an order.
- \`HTTPException(404)\`: Tells the client that the order does not exist.

This is a learning version. Data is lost when the program stops. A real service needs a database, login, permissions, safe retries, and tests.

## 11. Security: never trust the app blindly

A mobile app runs on a user's device. A user can change the app or send requests manually.

The backend must check:
- Is the user logged in?
- Does this user own the order?
- Is the quantity valid?
- Is the price correct?
- Is the requested action allowed in the current order state?

Never assume that hiding a button in the app is enough to protect an operation.

## 12. Interview questions with simple answers

**Q1. What is an API?**  
A set of rules that allows one software component to request work or information from another.

**Q2. What is REST?**  
A common API design style that uses resources, URLs, and HTTP methods.

**Q3. What is the difference between POST and GET?**  
GET reads information. POST submits data or creates/processes an operation.

**Q4. Why is pagination important?**  
It avoids sending too much data in one response and reduces work for the server and database.

**Q5. What is idempotency?**  
Repeating the same operation with the same key does not create the effect twice. It is especially important for payments and order creation.

**Q6. When might you choose GraphQL?**  
When different screens need different combinations of related data and client-selected fields are useful.

**Q7. When might you choose gRPC?**  
For communication between backend services when typed contracts and efficient communication are useful.

## 13. Exercises with answers

### Exercise 1: Design an API to show a user's orders

**Answer:** Use GET /orders. The backend must identify the logged-in user and return only that user's orders. Add pagination for large lists.

### Exercise 2: The app sends the same payment twice

**Answer:** Use an idempotency key. Save the key and operation result on the backend. A retry with the same key should return the existing result.

### Exercise 3: User A changes the order ID in the URL to User B's order

**Answer:** The backend must check ownership for every request. Knowing an order ID is not permission to read that order.

### Exercise 4: The app needs only product name and price

**Answer:** A simple REST endpoint can return those fields. GraphQL may also be suitable if the application already uses it and clients need flexible field selection. Choose the simplest API that fits the product.

## 14. What you should be able to explain

- What an API does.
- How a request and response look.
- Common HTTP methods and status codes.
- Why pagination is needed.
- Why payment retries can be dangerous.
- What an idempotency key does.
- The basic difference between REST, GraphQL and gRPC.

## 15. Chapter recap

An API is the agreed way for an app and backend to communicate. A good API has clear requests, responses, errors, and security checks. Pagination controls large responses. Idempotency protects important operations from duplicate requests. REST, GraphQL and gRPC are different tools for different communication needs.
