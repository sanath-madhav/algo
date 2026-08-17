# Microservices Architecture

## Monolith vs Microservices

### Monolith
All functionality in one deployable unit. Simple to start; becomes problematic at scale.

```
┌─────────────────────────────────────┐
│           Monolith                   │
│  User Module   Order Module          │
│  Product Module  Payment Module      │
│  Notification    Analytics           │
│            ↓                         │
│         Database                     │
└─────────────────────────────────────┘
```

**Monolith problems at scale**:
- One slow or buggy module affects the whole app
- Deployment of small change requires full redeploy (risky, slow)
- Can only scale the whole app, not individual bottlenecks
- Large codebase, long CI/CD cycles, merge conflicts between teams
- Technology lock-in: all modules use the same language/framework

### Microservices
Application decomposed into small, independently deployable services, each owning its domain.

```
         API Gateway
              │
   ┌──────────┼──────────┐
   ↓          ↓          ↓
User Svc   Order Svc  Product Svc
   │          │           │
  DB1        DB2         DB3 (each owns its data)
```

**Benefits**:
- Independent deployment: deploy User Service without touching Order Service
- Independent scaling: scale only the Order Service if that's the bottleneck
- Technology diversity: use Python for ML service, Go for high-throughput API
- Fault isolation: Order Service crash doesn't take down User Service
- Team autonomy: each team owns their service end-to-end

## Decomposing a Monolith

### Domain-Driven Design (DDD) — Bounded Contexts
Each service corresponds to a bounded context: a domain area with its own language, models, and data.

**Identify boundaries by**:
- Conway's Law: teams that communicate closely → services that communicate closely
- Data ownership: which data changes together? Which needs to be consistent?
- Business capability: what business function does it represent?

**Example**: E-commerce decomposition:
```
User Service         → authentication, profiles, preferences
Catalog Service      → products, search, inventory counts
Order Service        → orders, order status, order history
Payment Service      → payment processing, refunds
Notification Service → emails, push, SMS
Shipping Service     → shipping rates, tracking
```

### Domain Events as Boundaries
Services communicate primarily via events, not synchronous calls. If Service A frequently needs to ask Service B for data in real-time, they may be in the same domain — consider merging.

## Service Communication

### Synchronous (Request-Response)

#### REST over HTTP
- Simple, widely understood, stateless
- Use for: user-facing APIs, simple CRUD, public APIs

#### gRPC (Protocol Buffers)
- Binary protocol; ~5x faster serialization than JSON
- Strongly typed with `.proto` schema definitions
- Bidirectional streaming
- Use for: high-throughput internal service calls, latency-sensitive paths

```protobuf
service OrderService {
  rpc CreateOrder(CreateOrderRequest) returns (OrderResponse);
  rpc GetOrderStream(GetOrderRequest) returns (stream OrderEvent);
}
```

### Asynchronous (Event-Driven)
Services emit events to a message broker; other services subscribe.

```
Order Service → "order.created" event → Message Broker
                                              ├─> Payment Service (processes payment)
                                              ├─> Notification Service (sends email)
                                              └─> Analytics Service (records event)
```

**Pros**: Loose coupling; fault isolation; natural fan-out  
**Cons**: Harder to trace flows; eventual consistency; harder to test

### Choreography vs Orchestration

**Choreography**: Services react to events independently. No central coordinator.
```
Order created → Payment processes → Payment completed → Shipping ships → Shipped event → ...
```
Pros: Decoupled; resilient. Cons: Hard to see the overall flow; distributed logic.

**Orchestration**: A central orchestrator (workflow engine) directs each step.
```
Order Orchestrator → calls Payment Service → calls Shipping Service → calls Notification Service
```
Pros: Clear workflow; easy to monitor. Cons: Orchestrator is coupled to all services.

## Data Management in Microservices

### Database per Service
Each service owns its data store. No direct DB access across services.

```
User Service   → PostgreSQL (user profiles)
Order Service  → PostgreSQL (orders)
Product Service → MongoDB (catalog, flexible schema)
Session Service → Redis (fast, TTL)
Activity Service → Cassandra (time-series)
```

**Enforces boundaries**: Services must communicate via API, not DB.

### Challenges

**Joins across services**: Can't do SQL JOINs across service databases. Solutions:
- API Composition: Aggregate data at application layer (or BFF)
- CQRS with read models: Maintain denormalized read tables updated via events

**Distributed transactions**: Can't do ACID across multiple DBs. Use Saga pattern.

**Consistency**: Between services, eventual consistency is the norm.

## Service Discovery

### Client-Side Discovery
Client queries a registry (Consul, etcd) to find service instances, then load-balances itself.

```
Client → Service Registry → "User Service: [10.0.0.1:8080, 10.0.0.2:8080]"
Client → picks one → 10.0.0.1:8080
```

### Server-Side Discovery
Client sends to load balancer; LB queries registry and routes.

```
Client → Load Balancer → Service Registry → routes to instance
```

**Tools**: Consul, Eureka, Kubernetes Services (DNS-based), AWS Cloud Map

## Operational Concerns

### Distributed Tracing
A single user request may touch 10 services. Tracing provides end-to-end visibility.

```
Request ID: abc123
  → API Gateway (2ms)
  → User Service (5ms)
  → Order Service (15ms)
    → DB query (10ms)
  → Payment Service (30ms)
  Total: 52ms
```
Tools: Jaeger, Zipkin, AWS X-Ray, OpenTelemetry

### Centralized Logging
Each service logs to a central aggregator with the trace/correlation ID.

Tools: ELK Stack (Elasticsearch, Logstash, Kibana), Grafana Loki, Datadog

### Health Checks and Circuit Breakers
Each service exposes `/health`. Orchestration layer (Kubernetes) restarts unhealthy services. Circuit breakers stop cascading failures (see Circuit Breaker file).

## Strangler Fig Pattern

How to migrate from monolith to microservices without a big-bang rewrite:

1. New functionality goes into new services from day one
2. Gradually extract existing features from the monolith: one service at a time
3. Route traffic to new service; old monolith code eventually removed
4. Repeat until monolith is gone

```
Phase 1: Monolith handles everything, new Payment Service carved out
Phase 2: Notification Service carved out
Phase 3: Order Service carved out
...
Phase N: Monolith is gone
```

## Interview Tips

- "Microservices" is not the answer to every scale problem. Mention the operational overhead: distributed tracing, service discovery, network latency, distributed transactions. Start with monolith, decompose when there's a real reason.
- Service boundaries are the hardest part. Lead with DDD/bounded contexts — it signals maturity.
- Always pair microservices with: API Gateway, service discovery, distributed tracing, circuit breakers. These are the operational primitives.
- The "database per service" rule is critical — violating it creates hidden coupling.
- Choreography vs orchestration is a common deep-dive. Know the trade-offs.
