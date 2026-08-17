# Load Balancing

## What It Does

A load balancer distributes incoming traffic across multiple backend servers to maximize throughput, minimize latency, and eliminate single points of failure.

```
                    ┌─────────────────┐
Clients ──────────> │  Load Balancer  │ ──────> Server 1
                    │                 │ ──────> Server 2
                    └─────────────────┘ ──────> Server 3
```

## L4 vs L7 Load Balancing

### Layer 4 (Transport Layer)
Operates on TCP/UDP. Routes based on IP address and port. Does not inspect packet contents.

- **Pros**: Very fast, less overhead, handles any protocol
- **Cons**: No content-aware routing, can't route based on URL/headers
- **Use when**: Raw throughput matters; protocol is not HTTP

### Layer 7 (Application Layer)
Operates on HTTP/HTTPS. Routes based on URL paths, headers, cookies, request content.

- **Pros**: SSL termination, content-based routing, A/B testing, rate limiting
- **Cons**: More CPU-intensive; requires understanding the protocol
- **Use when**: Web applications, APIs, microservices

```
L7 Routing Example:
  /api/*       → API Server cluster
  /static/*    → CDN / Static server
  /admin/*     → Admin server (with auth check)
  Cookie: beta → Beta server cluster (A/B test)
```

## Load Balancing Algorithms

### Round Robin
Requests distributed sequentially across servers: 1, 2, 3, 1, 2, 3...

- **Good for**: Servers with similar capacity and request cost
- **Bad for**: Sessions (requests from same client go to different servers)

### Weighted Round Robin
Like round robin, but servers with higher weights receive proportionally more traffic.

```
Server A (weight 3): gets 3 out of 5 requests
Server B (weight 2): gets 2 out of 5 requests
```
Use when servers have different hardware capacity.

### Least Connections
New request goes to the server with the fewest active connections.

- **Good for**: Long-lived connections (WebSockets), variable request durations
- **Slightly more overhead**: LB must track connection counts

### Weighted Least Connections
Least connections adjusted by server weight. Best of both worlds for heterogeneous fleets.

### IP Hash
Hash the client's IP to always route to the same server.

- **Good for**: Session affinity without cookie management
- **Bad for**: If popular IPs concentrate on one server; breaks if server list changes

### Least Response Time
Route to server with lowest average response time + fewest connections. Requires active latency monitoring.

### Random
Pick a server randomly. Surprisingly effective at scale (power of two choices: pick two random servers, choose the less loaded one).

## Session Persistence (Sticky Sessions)

Some applications require that a user's requests always go to the same server (e.g., in-memory sessions).

Methods:
- **Cookie-based**: LB injects a cookie with the server ID
- **IP-based**: Hash the client IP (unreliable with NAT)
- **Server-side session store**: Best practice — externalize sessions to Redis; then you don't need sticky sessions at all

## Health Checks

Load balancers continuously probe backend servers:

- **Active checks**: LB sends periodic pings/HTTP requests to `/health`
- **Passive checks**: LB monitors actual traffic for errors; marks server unhealthy on repeated failures

On failure: traffic is redistributed to healthy servers. On recovery: server is gradually reintroduced.

```
Health check response:
{
  "status": "ok",
  "db": "ok",
  "cache": "ok",
  "version": "1.4.2"
}
```

## Active-Active vs Active-Passive

### Active-Active
Multiple LBs handle traffic simultaneously. More throughput; DNS or Anycast routes to both.

```
Clients → LB1 (active) → Servers
       → LB2 (active) → Servers
```

### Active-Passive
One LB handles traffic; standby LB takes over on failure. Simpler; LB itself is the bottleneck.

```
Clients → LB1 (active) → Servers
          LB2 (standby, monitors LB1)
```

## SSL Termination

The load balancer handles TLS decryption, then communicates with backends over plain HTTP.

**Pros**: Offloads CPU from servers; centralized cert management  
**Cons**: Traffic between LB and backends is unencrypted (mitigate with mTLS or a secure internal network)

## Hardware vs Software

| | Hardware (F5, Citrix) | Software (nginx, HAProxy, AWS ALB) |
|-|----------------------|-----------------------------------|
| Performance | Very high (purpose-built) | Good (commodity hardware) |
| Cost | Very expensive | Low to moderate |
| Flexibility | Limited | Highly configurable |
| Scaling | Vertical only | Horizontal |
| Use case | Legacy enterprise, high compliance | Modern cloud, microservices |

## Global Server Load Balancing (GSLB)

Combines DNS with health-checking to route users to the nearest healthy data center globally. Sits above regional load balancers.

```
Global LB (DNS-based)
├── US-East  → Regional LB → Servers
├── US-West  → Regional LB → Servers
└── EU       → Regional LB → Servers
```

## Interview Tips

- A load balancer removes the single point of failure but can itself become one — always mention deploying LBs in pairs (active-active or active-passive).
- Sticky sessions are a smell: prefer externalizing state so any server can handle any request.
- Know the difference between L4 and L7 — interviewers test this because it shows whether you understand the protocol stack.
- In cloud designs, always specify which managed LB you'd use (AWS ALB/NLB, GCP Cloud Load Balancing, Azure Load Balancer) and why.
- When asked "how do you handle 10x traffic?" — horizontal scaling behind a load balancer is always step one.
