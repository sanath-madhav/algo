# Client-Server Architecture

---

## 1. Problem

Every networked application needs a way for one machine to request data or computation from another. Without a defined model, systems are ad-hoc, non-interoperable, and impossible to scale. Specifically:

- **How does a browser ask a server for a webpage?**
- **How does a mobile app communicate with a backend?**
- **How do two services in a datacenter talk to each other?**
- When demand increases, how do you add capacity without rewriting the application?
- If the server crashes, how does the client know what to do?

---

## 2. Solutions

### Solution A — Request-Response (HTTP)
The most common model. Client sends a request; server processes it and returns a response. Stateless by design: each request carries all the information needed.

```
Client                         Server
  │── GET /api/user/42 ────────>│
  │                             │── query DB
  │<── 200 OK { name: "Alice" }─│
```

**HTTP Methods map to intent:**

| Method | Purpose | Safe? | Idempotent? |
|--------|---------|-------|-------------|
| GET | Read resource | Yes | Yes |
| POST | Create resource | No | No |
| PUT | Replace resource | No | Yes |
| PATCH | Partial update | No | No |
| DELETE | Remove resource | No | Yes |

### Solution B — WebSockets (Persistent Bidirectional)
Client and server upgrade an HTTP connection to a persistent socket. Either side can push messages at any time.

```
Client               Server
  │── HTTP Upgrade ──>│
  │<── 101 ───────────│
  │<══ push event ════│  (server initiates)
  │══ send message ══>│  (client initiates)
```

### Solution C — Server-Sent Events (SSE)
HTTP connection kept open; server pushes a stream of events. One-directional only (server → client).

### Solution D — Long Polling
Client holds the HTTP request open. Server responds only when there's data. Client immediately re-polls.

### Stateless vs Stateful

| Model | State Stored | Scale Strategy | Risk |
|-------|-------------|----------------|------|
| Stateless | On client (JWT, cookie) | Any server handles any request | None — scales freely |
| Stateful | On server | Sticky sessions required | Server crash loses session |

**Best practice:** Keep HTTP stateless. Externalize session state to Redis. Send a JWT per request.

---

## 3. Trade-offs

| Approach | Latency | Scalability | Complexity | Best For |
|----------|---------|-------------|------------|---------|
| HTTP Request-Response | Medium (1 RTT) | Excellent (stateless) | Low | APIs, CRUD, web pages |
| WebSockets | Very low (persistent) | Moderate (long-lived connections) | Medium | Chat, real-time collaboration, gaming |
| SSE | Low | Good | Low | Live feeds, notifications, dashboards |
| Long Polling | Medium-High | Moderate | Low-Medium | Simple near-real-time without WS |

**Stateless trade-off:** Every request carries auth token → slightly more bytes per request. Worth it: any server handles any request, horizontal scaling is trivial.

**WebSocket trade-off:** Persistent connections consume server resources even when idle. Need connection pooling and heartbeats. Harder to load balance (must route by connection, not request).

---

## 4. Best Industrial Approach

**REST over HTTPS** is the universal baseline for APIs. All major platforms (AWS, Google, Stripe, Twilio) expose REST APIs.

**WebSockets** for real-time: Slack, Discord, Figma, Google Docs all use WebSockets for their collaborative/live features.

**SSE** where push is one-directional and simplicity matters: GitHub uses SSE for live feed updates.

**Production pattern:**
- Stateless REST API behind a load balancer
- JWT tokens for auth (validated per request, no server-side session store)
- WebSocket server for real-time features, with Redis Pub/Sub for multi-node broadcasting
- HTTP/2 (multiplexed streams, no head-of-line blocking) for high-concurrency API services
- HTTP/3 (QUIC) at the CDN edge for mobile users with lossy connections

**Status code discipline matters:** 4xx = client's fault (don't retry blind), 5xx = server's fault (safe to retry with backoff), 429 = rate limited (retry after `Retry-After` header).
