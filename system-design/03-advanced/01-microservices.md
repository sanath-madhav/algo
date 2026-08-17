# Microservices Architecture

---

## 1. Problem

As a monolithic application grows:

- **Deployment risk:** Every deploy touches the entire application. A bug in the notification module blocks deploying a payment fix.
- **Scaling inefficiency:** You can only scale the whole application. If only the search service is overloaded, you must replicate the entire monolith (including unused modules).
- **Team collision:** 50 engineers in one codebase means constant merge conflicts, long CI queues, and coordination overhead.
- **Technology lock-in:** The monolith forces everyone onto the same language, framework, and DB. Using Python for ML and Go for a high-throughput API is impossible.
- **Fault propagation:** A memory leak in the recommendations module crashes the entire server — including the checkout flow.
- **Long release cycles:** Testing the full monolith for every change slows delivery. Feature velocity drops.
- **Organizational coupling:** Team A cannot ship without Team B's sign-off on shared code paths.

---

## 2. Solutions

### Solution A — Service Decomposition by Domain (DDD)

Identify bounded contexts using Domain-Driven Design. Each context becomes a service with its own data, API, and team.

```
E-commerce monolith → decompose into:
  User Service      (profiles, auth, preferences)
  Catalog Service   (products, search, categories)
  Order Service     (orders, order status, history)
  Payment Service   (payment processing, refunds)
  Notification Svc  (email, SMS, push)
  Shipping Service  (rates, tracking, carriers)
```

**Rule:** Each service owns its data. No direct cross-service DB access. Communicate via API or events only.

### Solution B — Synchronous Communication (REST / gRPC)

| Protocol | Format | Speed | Use When |
|----------|--------|-------|---------|
| REST/HTTP | JSON | Moderate | User-facing, public APIs, simple queries |
| gRPC | Protobuf (binary) | Fast (~5×) | High-throughput internal calls, streaming |
| GraphQL | JSON | Moderate | Flexible queries, BFF aggregation |

### Solution C — Asynchronous Communication (Events)

Services emit domain events to a message broker. Subscribers react independently.

```
Order Service → "OrderPlaced" event → Kafka
    Payment Service:    on OrderPlaced → charge card
    Inventory Service:  on OrderPlaced → reserve stock
    Notification Svc:   on OrderPlaced → send confirmation email
```

### Solution D — Service Discovery

Services register themselves and discover each other via a registry — not hardcoded addresses.

| Type | How | Tools |
|------|-----|-------|
| Client-side | Client queries registry, load-balances itself | Consul, Eureka |
| Server-side | Client sends to LB; LB queries registry | AWS ALB + Cloud Map |
| DNS-based | Service name resolves to IP list via internal DNS | Kubernetes DNS, Consul DNS |

### Solution E — Strangler Fig Pattern (Migration Strategy)

Don't rewrite the monolith. Extract one service at a time.

```
Phase 1: New Payment Service extracted; all payment traffic routed to it
Phase 2: Extract Notification Service; monolith calls it via API
Phase 3: Extract Order Service
...
Phase N: Monolith is empty; decommission it
```

New features always go into new services. Old functionality migrates incrementally.

---

## 3. Trade-offs

| | Monolith | Microservices |
|-|---------|--------------|
| Deployment | Simple, atomic | Complex, independent per service |
| Scaling | Whole app only | Per-service, granular |
| Latency | Zero (in-process) | Network hops between services |
| Consistency | ACID within one DB | Eventual across services |
| Debugging | Single log stream | Distributed tracing required |
| Testing | Integration tests straightforward | Contract testing complexity |
| Team autonomy | Low | High |
| Operational overhead | Low | Very high |

**The distributed systems tax:** Every inter-service call adds network latency, failure probability, and observability complexity. A simple monolith operation that touches 3 tables becomes 3 service calls, each of which can timeout, fail, or return stale data.

**Don't distribute prematurely.** A well-structured modular monolith with clear internal boundaries serves most teams better than microservices below ~50 engineers. The organizational benefit of microservices (independent teams, independent deploys) is the primary driver — not raw performance.

---

## 4. Best Industrial Approach

**Netflix** — the canonical microservices pioneer. 700+ services. Each team owns 2–10 services. Deploys hundreds of times per day. Key learnings: circuit breakers (Hystrix → Resilience4j), distributed tracing (Zipkin), chaos engineering (Chaos Monkey).

**Uber** — went from monolith → microservices → "macroservices" (fewer, larger services). Found that too many tiny services created too much coordination overhead. Consolidated back to domain-sized services.

**Amazon** — "you build it, you run it." Each team owns their services end-to-end, including on-call. Small teams (two-pizza rule). Services communicate via APIs only — the famous internal API mandate from Jeff Bezos.

**Production primitives every microservices system requires:**

| Primitive | Tool |
|-----------|------|
| API Gateway | Kong, AWS API Gateway |
| Service discovery | Consul, Kubernetes DNS |
| Distributed tracing | Jaeger, Zipkin, AWS X-Ray, OpenTelemetry |
| Centralized logging | ELK Stack, Grafana Loki, Datadog |
| Metrics | Prometheus + Grafana |
| Circuit breakers | Resilience4j, Istio (service mesh) |
| Container orchestration | Kubernetes |
| CI/CD per service | GitHub Actions, ArgoCD |

**Start with a modular monolith.** Extract services when you have a clear reason: a specific scaling bottleneck, a team autonomy requirement, or a technology boundary. Never extract just because you've heard microservices are "better."
