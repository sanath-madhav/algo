# Client-Server Architecture

## What It Is

The client-server model is the foundation of nearly every networked application. A **client** initiates requests; a **server** processes them and returns responses. The two communicate over a network using defined protocols.

```
  Client                     Server
  ------                     ------
  Browser / Mobile App       Web Server / API Server
       |                          |
       |--- HTTP Request -------->|
       |                          |--- DB Query --> Database
       |                          |<-- DB Result --
       |<-- HTTP Response --------|
```

## Core Concepts

### Request-Response Cycle

1. Client sends an HTTP/HTTPS request (method, URL, headers, optional body)
2. DNS resolves the hostname to an IP address
3. TCP connection established (TLS handshake for HTTPS)
4. Server receives request, processes it, returns response
5. Client renders or processes the response

### HTTP Methods

| Method | Purpose | Idempotent | Safe |
|--------|---------|-----------|------|
| GET | Read resource | Yes | Yes |
| POST | Create resource | No | No |
| PUT | Replace resource | Yes | No |
| PATCH | Partial update | No | No |
| DELETE | Remove resource | Yes | No |

### HTTP Status Code Groups

| Range | Meaning | Examples |
|-------|---------|---------|
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirect | 301 Permanent, 302 Temporary, 304 Not Modified |
| 4xx | Client error | 400 Bad Request, 401 Unauthorized, 404 Not Found, 429 Rate Limited |
| 5xx | Server error | 500 Internal Error, 502 Bad Gateway, 503 Service Unavailable |

## Stateless vs Stateful

### Stateless (HTTP default)
Each request contains all information needed to process it. Server holds no session state between requests.

**Pros**: Easy to scale horizontally — any server can handle any request.  
**Cons**: More data per request; auth token must be sent each time.

### Stateful
Server maintains session data across requests.

**Pros**: Richer server-side context; smaller request payloads.  
**Cons**: Sticky sessions required; harder to scale; server failure loses state.

**Common pattern**: Keep HTTP stateless; externalize state to Redis or a database (e.g., JWT tokens, session stores).

## Key Protocols

### TCP vs UDP

| TCP | UDP |
|-----|-----|
| Connection-oriented | Connectionless |
| Guaranteed delivery | Best-effort delivery |
| Ordered packets | No ordering guarantee |
| Slower | Faster |
| HTTP, FTP, SMTP | DNS, video streaming, gaming |

### WebSockets
Bidirectional, persistent connection between client and server. Used for real-time features: chat, live feeds, collaborative editing.

```
Client                    Server
  |-- HTTP Upgrade -------->|
  |<-- 101 Switching -------|
  |<===== Persistent WS ====|==>  (bidirectional)
```

### Long Polling vs Server-Sent Events (SSE)
- **Long Polling**: Client holds request open; server responds when data available; client immediately re-polls.
- **SSE**: Server pushes updates over a single persistent HTTP connection. One-directional (server → client).

## N-Tier Architecture

Most production systems have multiple tiers:

```
Presentation Tier    Application Tier      Data Tier
-----------------    ----------------      ---------
   Browser/App  <-->   API Server    <-->  Database
                            |
                        Cache Layer
                        Message Queue
```

**Two-tier**: Client talks directly to DB (desktop apps, early web).  
**Three-tier**: Client → App server → DB. Standard web app.  
**N-tier**: Additional layers for caching, queuing, microservices.

## Interview Tips

- Always clarify **what the client is**: browser, mobile app, IoT device, service-to-service? Each has different constraints.
- When asked about scale, the first lever is making servers stateless so you can add more of them.
- Distinguish between **latency** (time for one request) and **throughput** (requests per second). They trade off.
- Know the difference between HTTP/1.1 (sequential), HTTP/2 (multiplexed), and HTTP/3 (QUIC/UDP-based).
