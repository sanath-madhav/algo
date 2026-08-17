# API Gateway

## What It Is

An API Gateway is a single entry point for all client requests. It sits between clients and backend services, acting as a reverse proxy that handles cross-cutting concerns so individual services don't have to.

```
                         ┌─────────────────────────────────────┐
Clients                  │           API Gateway               │
  Browser ──────────────>│  • Authentication / Authorization   │──> User Service
  Mobile App ──────────> │  • Rate Limiting                    │──> Order Service
  Third-party ─────────> │  • SSL Termination                  │──> Payment Service
                         │  • Request Routing                  │──> Product Service
                         │  • Load Balancing                   │
                         │  • Request/Response Transform       │
                         │  • Logging & Tracing                │
                         └─────────────────────────────────────┘
```

## Core Responsibilities

### 1. Authentication & Authorization
Verify identity (authentication) and check permissions (authorization) once at the gateway — services behind it trust the gateway.

- Validate JWT tokens; inject user context (user_id, roles) as request headers
- OAuth2 token introspection
- API key validation

### 2. Rate Limiting & Throttling
Enforce per-client, per-endpoint, or per-tier limits centrally (see Rate Limiting file).

### 3. SSL/TLS Termination
Handle TLS at the gateway; communicate with backend services over plain HTTP on the internal network (or mTLS for zero-trust).

### 4. Request Routing
Route requests to appropriate backend services based on URL path, headers, or request content.

```
/api/users/*     → User Service
/api/orders/*    → Order Service
/api/products/*  → Product Service
/api/search/*    → Search Service
```

### 5. Load Balancing
Distribute traffic across service instances. Works in tandem with service discovery.

### 6. Request/Response Transformation
- Protocol translation: REST → gRPC internally
- Request enrichment: Add user context headers
- Response aggregation: Combine multiple service responses into one
- Schema validation: Reject malformed requests early

### 7. Observability
- Centralized access logging (one place to see all API traffic)
- Distributed tracing (inject trace IDs before forwarding)
- Metrics (latency, error rate, throughput by endpoint)

### 8. Caching
Cache responses at the gateway for repeated identical requests (GET endpoints, idempotent queries).

## API Gateway vs Load Balancer vs Reverse Proxy

| | Reverse Proxy (nginx) | Load Balancer | API Gateway |
|-|-----------------------|---------------|-------------|
| Protocol | L4/L7 | L4/L7 | L7 (HTTP, gRPC) |
| Auth | No | No | Yes |
| Rate limiting | Basic | No | Yes |
| Routing | URL-based | Algorithm-based | Rich (URL, header, body) |
| Transformation | Limited | No | Yes |
| Service discovery | No | Sometimes | Yes |
| Complexity | Low | Low | Medium-High |

## Backend for Frontend (BFF) Pattern

Instead of one generic API Gateway, create a dedicated gateway per client type. Each BFF is optimized for its client's data needs.

```
Mobile App  → Mobile BFF  → (aggregates from multiple services, returns mobile-optimized payload)
Web App     → Web BFF     → (different payload shape, richer data)
3rd Party   → Public API  → (limited, versioned, rate-limited)
```

**Why**: Mobile needs different data shapes than web; aggregating at the BFF avoids multiple round-trips from the client.

## Service Mesh vs API Gateway

These solve different problems and are often used together:

| | API Gateway | Service Mesh (Istio, Linkerd) |
|-|-------------|------------------------------|
| Traffic | North-South (client → cluster) | East-West (service → service) |
| Auth | External client auth | mTLS between services |
| Rate limiting | External client limits | Internal service limits |
| Observability | External traffic | Internal traffic |
| Examples | Kong, AWS API Gateway | Istio, Linkerd, Consul |

## Popular API Gateway Solutions

| Product | Type | Best For |
|---------|------|---------|
| **Kong** | Open-source + enterprise | Self-hosted, plugin ecosystem |
| **AWS API Gateway** | Managed cloud | AWS-native architectures |
| **nginx** | Reverse proxy + basic gateway | High performance, simple routing |
| **Traefik** | Cloud-native | Kubernetes, Docker, dynamic config |
| **Envoy** | Proxy (used by service meshes) | Foundation for Istio/Linkerd |
| **Apigee** | Enterprise API management | Large enterprise, API monetization |

## Circuit Breaking at the Gateway

The gateway can detect when a backend service is failing and stop forwarding requests (open the circuit), returning a cached response or error immediately.

```
Normal:    Client → Gateway → Service (healthy)
Failing:   Client → Gateway → Service (slow/errors) → Gateway detects
Open:      Client → Gateway → Gateway returns 503 (no hit to service)
Half-open: Gateway tries a probe request to service
Recovered: Gateway resumes routing
```

## Versioning via Gateway

Route by version header or URL prefix without touching backend services:

```
/api/v1/users → User Service v1 cluster
/api/v2/users → User Service v2 cluster

Accept-Version: v2 header → route to v2
```

Supports blue-green or canary deployments: gradually shift traffic from old to new version at the gateway.

## Interview Tips

- An API gateway is the first mention for cross-cutting concerns: auth, rate limiting, logging — don't scatter these across every service.
- Distinguish clearly between north-south traffic (API gateway) and east-west traffic (service mesh).
- BFF is a strong pattern for mobile vs web differences — shows systems thinking.
- Mention that the gateway can be a bottleneck and single point of failure — it must be deployed with HA (multiple instances, load balanced).
- For microservices: gateway + service mesh is the complete story; don't present them as alternatives.
