# API Gateway

---

## 1. Problem

In a microservices architecture, each service needs to handle auth, rate limiting, logging, SSL, and routing independently. This creates:

- **Cross-cutting concern duplication:** Every service reimplements authentication, logging, and rate limiting — inconsistently.
- **Hundreds of endpoints exposed:** Clients must know the address and protocol of every microservice. Service addresses change when they scale or move.
- **Inconsistent security:** One misconfigured service skips auth. Security holes are impossible to audit across 50 services.
- **Protocol mismatch:** Mobile clients speak REST/HTTP; internal services may use gRPC. Each client must handle every protocol.
- **Operational blind spot:** No single point to see all API traffic, measure latency, or alert on error rates.
- **Fan-out for aggregated responses:** A single mobile screen needs data from 5 microservices — 5 network round trips from the client.
- **Versioning chaos:** Every service manages its own API versioning, breaking clients randomly on updates.

---

## 2. Solutions

### Solution A — API Gateway (Centralized Edge)

A single entry point for all external traffic. Handles cross-cutting concerns before routing to backend services.

```
                    ┌──────────────── API Gateway ───────────────────┐
Client Request →    │ 1. Authenticate (JWT validation)                │
                    │ 2. Rate limit check (token bucket in Redis)     │
                    │ 3. Route by URL path / header                   │
                    │ 4. Transform request (add user-id header)       │
                    │ 5. Forward to target service                    │
                    │ 6. Log request + inject trace ID                │
                    └────────────────────────────────────────────────┘
                         ↓                  ↓                   ↓
                    User Service      Order Service       Product Service
```

### Solution B — Backend for Frontend (BFF)

Instead of one generic gateway, create a dedicated gateway per client type.

```
Mobile app   → Mobile BFF → aggregates data, returns mobile-optimized payload
Web app      → Web BFF    → richer data, different shape, more fields
Third parties → Public API → versioned, rate-limited, minimal surface area
```

Each BFF owns the aggregation logic for its client. Mobile BFF fetches from 5 services and returns one compact response; web BFF fetches more data for a richer UI.

### Solution C — Request Aggregation

The gateway calls multiple backend services in parallel and merges results into one response for the client.

```
GET /app/home
→ Gateway calls in parallel:
    UserService.getProfile(user_id)
    FeedService.getTimeline(user_id, limit=20)
    NotificationService.getUnreadCount(user_id)
→ Merge into single JSON response
→ Return to client (1 network round trip instead of 3)
```

### Solution D — Protocol Translation

Gateway accepts REST/HTTP from clients; forwards as gRPC to internal services that use it.

```
Client: POST /api/orders (REST/JSON)
→ Gateway translates to: OrderService.CreateOrder(CreateOrderRequest) via gRPC
→ Response: protobuf → JSON → Client
```

### Functions Gateway Provides vs Service Mesh

| Concern | API Gateway (External) | Service Mesh (Internal) |
|---------|----------------------|------------------------|
| Auth | Client auth (JWT, API keys) | Service-to-service mTLS |
| Rate limiting | Per-client limits | Per-service limits |
| Observability | External traffic metrics | Internal traffic metrics |
| Traffic direction | North-South (client → cluster) | East-West (service → service) |
| Examples | Kong, AWS API Gateway | Istio, Linkerd |

---

## 3. Trade-offs

| Decision | Benefit | Risk |
|----------|---------|------|
| Single gateway | One place for all cross-cutting concerns; consistent enforcement | New SPOF — gateway must be highly available and fast |
| BFF per client | Optimal payload per client; teams own their BFF | More services to maintain; logic duplication across BFFs |
| Request aggregation at gateway | Fewer client round-trips | Gateway becomes aware of business logic; violates separation of concerns |
| Protocol translation | Clients get simple REST; internal services use efficient gRPC | Gateway must understand both protocols |
| Heavy gateway logic | Reduces code in services | Gateway becomes a bottleneck; hard to deploy per-service changes |

**Gateway performance:** Every request goes through the gateway. A 2ms gateway overhead on a 10ms API call is 20% overhead. Profile, use in-memory caching for token validation results (avoid Redis roundtrip per request), and deploy multiple gateway instances behind a load balancer.

---

## 4. Best Industrial Approach

**AWS API Gateway** — fully managed, scales automatically, native integration with Lambda (serverless), Cognito (auth), WAF. The default for AWS-native architectures.

**Kong** — most widely adopted open-source gateway. Plugin ecosystem for auth, rate limiting, tracing, caching. Runs on Kubernetes via Ingress controller. Used by Spotify, T-Mobile, Nasdaq.

**Nginx / Nginx Plus** — battle-tested reverse proxy with gateway capabilities. High throughput, low memory footprint. Used as Kubernetes Ingress. Very configurable.

**Traefik** — cloud-native, auto-discovers services in Kubernetes/Docker. Zero-config routing based on container labels.

**Production pattern:**
1. External DNS → CloudFront (CDN + DDoS protection)
2. CloudFront → ALB (AWS load balancer, health checks)
3. ALB → API Gateway pods (Kong or custom, 3+ instances)
4. Gateway → target microservices (via service discovery)
5. Gateway validates JWT at edge (local validation, no Redis roundtrip)
6. Rate limit state in ElastiCache Redis (shared across all gateway instances)
7. All request traces injected with Trace-ID at gateway → propagated to all downstream services (OpenTelemetry)
8. Gateway metrics exported to Prometheus → Grafana dashboards per endpoint

**BFF in production (Netflix):** Netflix runs thousands of BFFs — one per device type (TV, mobile, web) and per region. Each BFF is a Node.js service that orchestrates calls to internal gRPC services and composes device-optimized responses. This pattern is called "API composition at the edge."
