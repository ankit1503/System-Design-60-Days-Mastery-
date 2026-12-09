# Day 05 — How Computers Talk to Each Other: Networking Basics

> **Today's goal:** Understand how your phone sends a request to a website, how that request reaches the correct computer, and how the answer comes back. We will use simple examples first and learn the technical names only after the idea is clear.

## 1. Start with a simple situation

You open a shopping app and tap **View my orders**. Your phone needs to ask a computer somewhere on the Internet for your order details.

How does your phone know where to send the message? How does the message find the correct application on that computer? How does the answer return?

That is what computer networking helps us understand.

Think of sending a parcel:
- You need the address of the building.
- You need to identify the person or department inside the building.
- The delivery company needs to know which road to take.

Computer networks solve similar problems using different kinds of addresses.

## 2. Three important things: IP address, port and MAC address

### IP address: the address of the computer on a network

An IP address helps data find the correct computer or network interface.

Example IPv4 address: \`192.0.2.10\`.

You can think of it like a building's street address. It helps the network find where the data should go.

### Port: which application should receive the data?

One computer can run many applications at the same time:
- A website server.
- A database.
- A chat service.
- A file transfer service.

The IP address gets data to the computer. A **port** helps the operating system deliver it to the correct application.

Think of the IP address as the building address and the port as the room number.

For example, a website using HTTPS commonly listens on port 443.

### MAC address: which device on this local network?

A MAC address is used to deliver data on a local network, such as your home Wi-Fi. It helps send a frame to the next device on that local network.

You do not need to memorize all address formats today. Remember the jobs:

| Name | Simple meaning |
|---|---|
| IP address | Which computer/network? |
| Port | Which application on that computer? |
| MAC address | Which device on this local network? |

## 3. Follow a request from your phone to a website

Suppose your phone wants to contact a server.

~~~mermaid
flowchart LR
  P["Your phone"] --> W["Home Wi-Fi router"]
  W --> I["Internet provider"]
  I --> R["Internet routers"]
  R --> S["Website server"]
~~~

What happens?

1. Your phone prepares the data.
2. It checks where the server is located.
3. It sends the data to your Wi-Fi router.
4. Your router forwards it to your Internet provider.
5. Routers on the Internet move it closer to the destination.
6. The server receives it and sends an answer back.

A router is like a road junction. It looks at where data needs to go and chooses the next direction.

## 4. Why do we need TCP and UDP?

Imagine sending information to another computer.

Some applications need every byte to arrive correctly and in the right order. Other applications care more about speed and can tolerate losing a small amount of data.

That is why we have different ways to send data.

### TCP: careful delivery

TCP is like sending a tracked parcel. The sender and receiver keep track of what was sent and received. Missing data can be sent again.

TCP provides:
- Reliable delivery.
- Correct order of bytes.
- Error detection and retransmission.
- Control so a fast sender does not overwhelm a slow receiver.

Common examples:
- Web browsing using HTTP/1.1 or HTTP/2.
- Database connections.
- File downloads.

### UDP: send the message without waiting for TCP-style confirmation

UDP sends separate packets called datagrams. It does not provide TCP's built-in promise of reliable, ordered delivery.

Imagine a live sports video. If one tiny piece is lost, waiting a long time to resend it may be worse than continuing with the next video data.

UDP is used in situations such as:
- Voice/video communication.
- Online games.
- DNS in common configurations.
- QUIC, which is used by HTTP/3.

UDP is not automatically better or faster. The application must decide how to handle lost data and congestion.

| TCP | UDP |
|---|---|
| Reliable ordered byte stream | Individual datagrams |
| Keeps track of delivery | No TCP-style delivery guarantee |
| Connection is established first | No TCP-style connection handshake |
| Good for data that must arrive correctly | Useful when timely delivery matters and loss can be handled |

## 5. How does TCP start a connection?

Before sending ordinary data, TCP performs a small three-step exchange called the **three-way handshake**.

~~~mermaid
sequenceDiagram
  participant P as Phone
  participant S as Server
  P->>S: SYN — I want to connect
  S->>P: SYN-ACK — I received that; I am ready
  P->>S: ACK — I received your reply
  Note over P,S: Connection is ready
~~~

You can think of it like a phone call:
1. You call.
2. The other person answers.
3. You confirm that you can hear them.

After this, both sides can exchange data.

## 6. A very important TCP fact: it sends a stream of bytes

Suppose your program sends two messages:

- HELLO
- WORLD

You might expect the receiver to get two separate messages. TCP does not promise that.

The receiver may get:
- HELLOWORLD in one read.
- HELLO and then WORLD.
- HEL in one read and LOWORLD in another.

Why? TCP transports a stream of bytes. It does not know where your application's messages begin and end.

So your application must decide how to separate messages. This is called **message framing**.

Common ways:
- Always send a fixed number of bytes.
- End each message with a special character such as a newline.
- Send the message length first, then the message.

## 7. What is a socket?

A socket is the programming interface that lets an application send and receive data over a network.

Think of it as a communication endpoint.

A server generally:
1. Creates a socket.
2. Chooses the port on which it will listen.
3. Waits for a client.
4. Accepts the client's connection.
5. Reads and writes data.

A client:
1. Creates a socket.
2. Connects to the server's IP address and port.
3. Sends and receives data.
4. Closes the connection.

## 8. Try it yourself: a tiny Python server

Create a file named \`server.py\`:

~~~python
import socket

HOST = "127.0.0.1"
PORT = 9000

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind((HOST, PORT))
server.listen()

print("Server is waiting...")

connection, address = server.accept()
print("Client connected:", address)

message = connection.recv(1024)
print("Client says:", message.decode())

connection.sendall(b"Hello from server")

connection.close()
server.close()
~~~

Create another file named \`client.py\`:

~~~python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(("127.0.0.1", 9000))

client.sendall(b"Hello from client")
reply = client.recv(1024)

print("Server replied:", reply.decode())

client.close()
~~~

Run the server first, then run the client in another terminal.

Expected result:
- Server prints the client's message.
- Client prints "Hello from server".

### Understand the important lines

- \`socket.AF_INET\`: Use IPv4.
- \`socket.SOCK_STREAM\`: Use TCP.
- \`bind()\`: Choose the local address and port.
- \`listen()\`: Start waiting for connections.
- \`accept()\`: Accept one client connection.
- \`connect()\`: Client asks to connect to the server.
- \`sendall()\`: Send all bytes.
- \`recv(1024)\`: Read up to 1,024 bytes. It may return fewer.

This is a learning example. A real server must handle many clients, partial messages, timeouts, errors, and security.

## 9. What are latency and bandwidth?

Imagine a water pipe.

- **Bandwidth** is like how wide the pipe is: how much data can travel per second.
- **Latency** is like how long one drop takes to reach the other end.

A connection can have high bandwidth but still have noticeable latency. Downloading a large file depends heavily on bandwidth; a small request that needs several back-and-forth exchanges can be affected heavily by latency.

Example:
- A 100 MB file takes longer on a 10 Mbps connection than on a 100 Mbps connection.
- A tiny request can still feel slow if the server is far away or needs many network round trips.

## 10. Common problems and what they mean

| Error or symptom | Simple meaning | What to check |
|---|---|---|
| Connection refused | The computer replied, but nothing accepted the connection on that port (or it was actively rejected) | Is the server running? Is the port correct? |
| Connection timeout | No usable reply arrived before the deadline | Network route, firewall, server health |
| DNS error | The name could not be resolved | Hostname and DNS settings |
| Connection reset | The other side or a network device abruptly closed the connection | Server logs, proxy, protocol |
| Slow download | Data is moving slowly | Network speed, packet loss, server and client |

Useful commands:

~~~bash
# Find an IP address for a name
nslookup example.com

# Test whether a TCP port can be reached
nc -vz example.com 443

# Show listening TCP ports on Linux
ss -lnt
~~~

A successful connection does not mean the website itself is healthy. It only means the network connection was established.

## 11. Interview questions with simple answers

**Q1. What is the difference between an IP address and a port?**  
The IP address helps data reach the correct computer. The port helps the computer deliver it to the correct application.

**Q2. Why do we use TCP?**  
When an application needs data to arrive reliably and in order.

**Q3. Why do we use UDP?**  
When sending separate packets is useful and the application can handle loss or implement its own reliability.

**Q4. Does one TCP send always become one TCP receive?**  
No. TCP is a stream. The application must decide how to separate messages.

**Q5. What is a socket?**  
A communication endpoint that an application uses to send and receive network data.

**Q6. What is a router?**  
A device that forwards network traffic toward its destination.

## 12. Exercises with answers

### Exercise 1: Which address does what?

**Question:** Your phone connects to a server at IP address 203.0.113.10 on port 443. What does each value tell us?

**Answer:** The IP address identifies the destination network interface. Port 443 identifies the application endpoint, commonly HTTPS.

### Exercise 2: TCP or UDP?

**Question:** Choose a suitable starting point for a file download and a live voice call.

**Answer:** TCP is a common choice for file downloads because missing data must be recovered. Real-time voice often uses UDP-based transport because waiting for old audio can be worse than losing a small packet. Modern protocols may add their own reliability on top.

### Exercise 3: Why did the server receive two messages together?

**Answer:** TCP does not preserve message boundaries. The application must use a separator, fixed-size message, or length header.

### Exercise 4: Connection refused

**Question:** Your client connects to localhost port 9000 and gets "connection refused". What do you check?

**Answer:** Check that the server is running, listening on port 9000, and using the same address family and protocol as the client.

## 13. What you should be able to explain

- How a request travels from your phone to a server.
- IP address versus port versus MAC address.
- TCP versus UDP.
- The TCP three-way handshake.
- Why TCP does not preserve message boundaries.
- What a socket does.
- Latency versus bandwidth.

## 14. Chapter recap

Your phone does not magically talk to a website. It sends data through network layers. IP helps the data reach the destination computer. Ports help it reach the correct application. TCP or UDP decides how the data is transported. A socket gives your program a way to use that network connection.

Once this flow is clear, topics such as DNS, HTTP, load balancers, and APIs become much easier.
