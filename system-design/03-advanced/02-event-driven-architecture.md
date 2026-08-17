# Event-Driven Architecture

---

## 1. Problem

Synchronous service-to-service calls create brittle systems at scale:

- **Temporal coupling:** Service A blocks until Service B responds. If B is slow, A is slow. If B is down, A fails.
- **Fan-out rigidity:** To notify 10 services of a new event, A must know about and call all 10. Adding a new subscriber requires changing A.
- **Lost events on crash:** A creates an order, then crashes before notifying inventory — the notification is permanently lost.
- **No audit trail:** Synchronous calls leave no record of what happened. Debugging "why was this user charged?" requires tracing logs across 5 services.
- **No replay:** If the analytics service was down for 2 hours, all events during that window are gone forever.
- **Cascading load:** Black Friday traffic spike on the order service immediately cascades to payment, inventory, notification — all buckle simultaneously.
- **Slow batch processes:** Nightly jobs that process the day's events create delays. Real-time processing requires always-on consumers.

---

## 2. Solutions

### Solution A — Event Pub/Sub

Producer emits an event. Multiple independent consumer groups subscribe. Decoupled: producer doesn't know or care who consumes.

```
Order Service → "OrderPlaced" event → Kafka Topic
                                          ├──> Payment Consumer Group
                                          ├──> Inventory Consumer Group
                                          ├──> Notification Consumer Group
                                          └──> Analytics Consumer Group
```

### Solution B — Choreography

Each service reacts to events from other services and emits its own events. No central coordinator. The workflow emerges from individual reactions.

```
OrderService:    on CREATE → emit OrderPlaced
PaymentService:  on OrderPlaced → process payment → emit PaymentCompleted | PaymentFailed
InventoryService: on PaymentCompleted → reserve stock → emit StockReserved | StockFailed
ShippingService: on StockReserved → create shipment → emit ShipmentCreated
```

### Solution C — Orchestration

A central workflow engine tells each service what to do next. The flow is explicit and centrally monitored.

```
OrderOrchestrator:
  1. → PaymentService.processPayment()
  2. → InventoryService.reserve()
  3. → ShippingService.createShipment()
  4. On any failure: run compensating transactions
```

### Solution D — Outbox Pattern (Critical for Reliability)

Ensures that writing to DB and publishing an event are atomic — either both happen or neither does.

```
Problem without outbox:
  1. Write order to DB ✓
  2. Publish event to Kafka ✗ (crash)
  → Order exists, but downstream never notified (silent data inconsistency)

Solution — Outbox:
  Transaction:
    INSERT INTO orders (...) VALUES (...)
    INSERT INTO outbox (event_type, payload, status='pending')
    COMMIT  ← both writes or neither

  Outbox Relay process:
    SELECT * FROM outbox WHERE status='pending'
    → publish to Kafka
    → UPDATE outbox SET status='published'
```

Debezium (CDC) can replace the relay: it reads the DB's WAL (write-ahead log) and publishes changes as events automatically — no outbox table polling needed.

### Solution E — Event Schema with Versioning

Events are immutable contracts. Schema changes must be backward compatible.

```json
{
  "specversion": "1.0",
  "type": "com.example.order.placed",
  "source": "/order-service",
  "id": "evt_xyz789",
  "time": "2024-01-15T10:30:00Z",
  "schemaversion": "2",
  "data": {
    "order_id": "ord_abc123",
    "user_id": "usr_42",
    "total": 59.99
  }
}
```

---

## 3. Trade-offs

| Approach | Coupling | Visibility | Consistency | Complexity |
|----------|---------|-----------|-------------|-----------|
| Choreography | Very low (only event contracts) | Distributed, hard to trace | Eventual | Low per-service, high globally |
| Orchestration | Medium (orchestrator knows all) | Centralized, easy to monitor | Eventual | Medium, clear workflow |
| Synchronous calls | High (direct dependency) | Easy to trace | Strong possible | Low |

**Choreography vs Orchestration:**

| | Choreography | Orchestration |
|-|-------------|--------------|
| Business logic location | Distributed across services | Central orchestrator |
| Adding new step | New service subscribes; zero change to existing services | Orchestrator must be updated |
| Debugging a failed flow | Aggregate logs from all services | Inspect orchestrator state |
| SPOF | None | Orchestrator (must be HA) |
| Use | Simple, stable flows | Complex, long-running, multi-step workflows |

**Eventual consistency trade-off:** In EDA, services update asynchronously. A user may see "order confirmed" while the inventory service hasn't yet reserved stock. Design the UI to handle intermediate states gracefully ("Your order is being processed").

**Event ordering trade-off:** Events within the same Kafka partition are ordered. Across partitions, order is not guaranteed. Partition by entity ID (order_id, user_id) to guarantee ordering per entity.

---

## 4. Best Industrial Approach

**Uber's event-driven platform:** Kafka-based, with schema registry (Protobuf). Every significant action in the system emits a domain event. Services subscribe to events they care about. Enables real-time analytics, ML feature pipelines, audit trails, and notifications from a single event stream.

**AWS EventBridge + SQS + SNS:** Fully managed event-driven pattern for AWS workloads. EventBridge routes events to targets based on rules. SQS provides durability and retry. SNS provides fan-out.

**Confluent Platform (Kafka-managed):** Used by LinkedIn, Netflix, Airbnb. Schema Registry ensures all events conform to schema. ksqlDB enables stream processing with SQL.

**Outbox pattern in production:**
- **Debezium** (CDC): reads PostgreSQL/MySQL WAL; emits every row change as a Kafka event. Zero application-level code needed. Used by Airbnb, Shopify, Zalando.
- **Transactional outbox:** Application writes to `outbox` table in same transaction. Background job polls and publishes.
- **Polling interval trade-off:** Poll every 100ms = lower latency, more DB load. Poll every 1s = higher latency, lower load. Debezium CDC has near-zero latency (streams WAL continuously).

**Production recommendation:**
- Use Kafka for high-throughput event streaming
- Schema Registry (Avro/Protobuf) for all events — enforces backward compatibility at publish time
- Outbox + Debezium CDC for reliable event publishing without two-phase commit
- Orchestration (Temporal.io) for complex multi-step workflows
- Choreography for simple, decoupled fan-out (notifications, analytics, audit)
