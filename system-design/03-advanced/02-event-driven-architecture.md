# Event-Driven Architecture

## Core Concept

In event-driven architecture (EDA), components communicate by producing and consuming **events** — immutable records of something that happened. Services are decoupled: producers don't know who consumes their events; consumers don't know who produces them.

```
Traditional (tight coupling):
  Order Service → HTTP call → Notification Service (blocked, dependent)

Event-driven (loose coupling):
  Order Service → "OrderPlaced" event → Event Bus
                                              ├──> Notification Service
                                              ├──> Inventory Service
                                              └──> Analytics Service
```

## Event Types

### Domain Events
Something meaningful happened in the business domain.

```json
{
  "type": "OrderPlaced",
  "occurred_at": "2024-01-15T10:30:00Z",
  "order_id": "ord_abc123",
  "user_id": "usr_42",
  "items": [{"sku": "PROD-1", "qty": 2}],
  "total": 59.99
}
```

### Integration Events
Events shared across service boundaries (may be a subset/transformation of a domain event).

### System Events
Infrastructure-level events: `NodeAdded`, `HealthCheckFailed`, `ScalingTriggered`.

## Event Anatomy

Good events are:
- **Immutable**: Once published, never changed
- **Self-contained**: Carry all context needed for consumers (don't require callbacks)
- **Named in past tense**: `OrderPlaced`, `PaymentFailed`, `UserDeactivated`
- **Versioned**: Include schema version for backward compatibility

```json
{
  "specversion": "1.0",     // CloudEvents spec
  "type": "com.example.order.placed",
  "source": "/order-service",
  "id": "evt_xyz789",
  "time": "2024-01-15T10:30:00Z",
  "datacontenttype": "application/json",
  "schemaversion": "2",
  "data": { ... }
}
```

## Choreography vs Orchestration

(See also: Microservices file)

### Choreography
Each service reacts to events independently. No central coordinator knows the full workflow.

```
OrderService:
  on: PaymentCompleted  → emit: OrderConfirmed
  on: PaymentFailed     → emit: OrderCancelled

InventoryService:
  on: OrderConfirmed    → reserve inventory → emit: InventoryReserved

ShippingService:
  on: InventoryReserved → create shipment → emit: ShipmentCreated
```

**Pros**: Highly decoupled; resilient to failures (each service handles its piece independently)  
**Cons**: Distributed business logic — no single place to see "where is this order in the flow?"; harder to debug; accidental coupling via event contracts

### Orchestration
A central saga orchestrator (stateful workflow service) tells each service what to do.

```
OrderSaga (orchestrator):
  1. Call PaymentService.processPayment()
  2. On success → Call InventoryService.reserve()
  3. On success → Call ShippingService.createShipment()
  4. On failure at any step → run compensating transactions
```

**Pros**: Clear workflow; centralized monitoring; easier to trace failures  
**Cons**: Orchestrator coupled to all services; single point of failure; can become a bottleneck

**Choosing**: Choreography for simple, few-step flows between stable services. Orchestration for complex, multi-step, long-running workflows.

## Eventual Consistency

In EDA, services update asynchronously — after an event is consumed, not during the original transaction. Reads may see temporarily stale data.

```
User places order:
  t=0:  OrderService writes order (state: "pending")
  t=0:  "OrderPlaced" event published
  t=5ms: PaymentService processes payment
  t=5ms: "PaymentCompleted" event published
  t=10ms: OrderService updates order state to "confirmed"

Read at t=3ms: order state may still be "pending" (not yet processed)
Read at t=15ms: order state is "confirmed"
```

Design for eventual consistency:
- Show "processing" state in UI instead of blocking
- Idempotent consumers: same event processed twice = same outcome
- Design compensating actions for rollback

## Outbox Pattern

**Problem**: Publishing an event and writing to DB in the same operation is two separate actions. Either can fail independently — leaving them inconsistent.

```
Naive approach (broken):
  1. Write order to DB ✓
  2. Publish event to Kafka ✗ (network failure)
  → Order saved but event never published; inventory never reserved
```

**Solution — Outbox pattern**:
1. Write business data and event to the **same DB transaction** (in an "outbox" table)
2. A separate **outbox relay** process reads unpublished events and publishes to Kafka
3. Mark events as published after successful delivery

```
Transaction:
  INSERT INTO orders (...)
  INSERT INTO outbox (event_type, payload, published=false)
  COMMIT

Outbox relay:
  SELECT * FROM outbox WHERE published=false
  Publish to Kafka
  UPDATE outbox SET published=true WHERE id=?
```

**Result**: Atomic "write + event" — either both happen or neither does (leverages DB transactions).

Tools: Debezium (CDC-based outbox), custom relay process, Transactional Outbox pattern.

## Event Sourcing

Store the sequence of events that led to the current state instead of storing the current state directly. (See dedicated CQRS/Event Sourcing file for full detail.)

```
Orders table (traditional): { id: 1, status: "shipped", total: 59.99 }

Events (event sourcing):
  [OrderPlaced, PaymentProcessed, InventoryReserved, OrderShipped]
  → Replay to get current state
```

## CQRS (Command Query Responsibility Segregation)

Separate write model (commands) from read model (queries). Commands go through event-sourced write side; read side subscribes to events and builds optimized query models (projections).

```
Write side (Command):
  CreateOrder command → OrderAggregate → OrderPlaced event → Event Store

Read side (Query):
  OrderPlaced event → update OrderSummaryReadModel (optimized for UI)
  → Query: GET /orders/42 → reads from read model (fast, denormalized)
```

## Event Schema Evolution

Events are public contracts. Breaking changes break consumers.

**Backward compatible** (additive):
- Add optional field: consumers that don't know about it ignore it ✓
- Never remove or rename required fields

**Breaking changes** (avoid or version):
- Remove a field consumers depend on
- Change field type
- Rename event

**Versioning strategies**:
- Version in event type: `OrderPlaced.v2`
- Version in schema registry (Confluent Schema Registry, AWS Glue)
- Consumer-driven contract testing (Pact)

## Interview Tips

- Lead with the problem EDA solves: coupling, scalability, fan-out. Then the trade-offs: eventual consistency, operational complexity.
- Outbox pattern is the mature answer to "how do you ensure reliable event publishing?" — it shows you've thought about failure modes.
- Distinguish choreography from orchestration clearly — this is a common probe question.
- Eventual consistency: always explain how you handle it from the user's perspective (optimistic UI, "order is processing" state).
- Event schema versioning is often overlooked by candidates — mentioning it signals production experience.
