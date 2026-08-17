# Load Balancing

---

## 1. Problem

A single server has finite CPU, memory, and network capacity. Without distribution:

- **Single point of failure:** One crash takes down the service.
- **Capacity ceiling:** Traffic beyond one machine's limit causes failures.
- **No zero-downtime deploys:** Taking down the only server = downtime.
- **Uneven geographic load:** All users hit the same server regardless of distance.
- **Cascading overload:** A burst of requests overwhelms one server; no mechanism to shed load.

---

## 2. Solutions

### Solution A — Layer 4 (Transport Layer) Load Balancing

Routes based on TCP/UDP — IP address and port only. Does not inspect the packet payload. Very fast.

```
Client → LB (sees IP:port) → routes to Server 1 or 2 or 3
         (no HTTP knowledge)
```

**Use when:** Non-HTTP protocols, raw throughput over routing intelligence.

### Solution B — Layer 7 (Application Layer) Load Balancing

Inspects HTTP headers, URL, cookies, body. Enables content-aware routing.

```
/api/users/*    → User service cluster
/api/orders/*   → Order service cluster
/static/*       → Static file server
Cookie: beta=1  → Beta cluster (A/B test)
```

Also handles: SSL termination, authentication headers, request rewriting, response compression.

### Solution C — Routing Algorithms

| Algorithm | How | Best For | Avoid When |
|-----------|-----|---------|-----------|
| Round Robin | 1→2→3→1→2→3 | Identical servers, stateless requests | Variable request cost |
| Weighted Round Robin | Higher-weight servers get proportionally more | Heterogeneous hardware | Uniform fleet |
| Least Connections | Route to server with fewest active connections | Variable request duration (WebSockets, streaming) | Overhead not worth it for fast requests |
| IP Hash | hash(client IP) → always same server | Stateful apps needing affinity | Server fleet changes (all mappings shift) |
| Least Response Time | Route to fastest-responding server | Latency-sensitive systems | Adds monitoring overhead |
| Random / Power of Two | Pick 2 random servers; choose less loaded | Very large fleets, simplicity | When load is highly uneven |

### Solution D — Health Checks

Load balancer continuously probes backend servers. On failure, removes from rotation. On recovery, gradually reintroduces.

```
Active:  LB polls GET /health every 5s → expects 200
Passive: LB watches live traffic; marks unhealthy on repeated 5xx
```

### Solution E — Active-Active vs Active-Passive

**Active-Active:** Multiple LBs share traffic simultaneously via DNS or Anycast. Full utilization; higher throughput.

**Active-Passive:** One LB handles traffic; standby promotes on primary failure. Simpler; idle standby wastes resources; failover takes seconds.

---

## 3. Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| L4 vs L7 | L4 is faster; L7 enables smart routing | L7 adds CPU overhead for TLS termination and header inspection |
| Sticky sessions | Required for stateful apps | Breaks horizontal scaling; uneven load; server failure loses session |
| More LB instances | Eliminates LB as SPOF | Cost; need LB-for-the-LB (Anycast, DNS round-robin) |
| Least connections | Optimal for long connections | Tracking connection count adds state and overhead |
| Health check frequency | Faster failure detection | More health check traffic; false positives on slow health endpoints |

**Sticky sessions are a design smell.** The root cause is server-side state. Fix the root cause: externalize sessions to Redis. Then all algorithms work and any server handles any request.

---

## 4. Best Industrial Approach

**AWS ALB (Application Load Balancer)** — L7, managed, scales automatically, native integration with Route 53, WAF, ACM (certs), ECS, EKS. The default choice for modern cloud apps.

**AWS NLB (Network Load Balancer)** — L4, ultra-high throughput, static IP, ideal for non-HTTP or extreme performance needs.

**GCP Cloud Load Balancing** — global Anycast LB; single IP routes to nearest healthy region worldwide. No regional LB in front of it.

**nginx / HAProxy** — open-source, self-managed, extremely configurable. Used at the edge or within Kubernetes as Ingress controllers.

**Production pattern:**
1. Route 53 (DNS) → Global Load Balancer (Anycast / CloudFront)
2. → Regional ALB (L7, terminates TLS, routes by URL)
3. → Service-level target groups (auto-scaling groups of EC2 or ECS tasks)
4. ALB deployed with cross-zone load balancing enabled
5. Health checks on `/health/ready` — LB removes an instance the moment it fails
6. Connection draining (deregistration delay): 30s — in-flight requests complete gracefully on scale-in
