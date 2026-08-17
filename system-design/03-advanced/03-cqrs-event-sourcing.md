# CQRS & Event Sourcing

## CQRS — Command Query Responsibility Segregation

### The Core Idea

Traditional CRUD uses the same model for reads and writes. CQRS splits them: a **Command** model handles writes (mutations), a **Query** model handles reads. They can use different data stores, schemas, and optimization strategies.

```
Traditional:
  App → Single Model → DB (same schema serves both reads and writes)

CQRS:
  Commands → Write Model (normalized, consistent) → DB (write)
                     ↓ events/replication
  Queries  → Read Model (denormalized, fast) ← Read DB (read)
```

### Why Split?

Write models need:
- ACID transactions
- Validation, invariants enforced
- Normalized data (avoid anomalies)

Read models need:
- Denormalized data (no joins at query time)
- Different shapes for different views (mobile vs desktop)
- High read throughput

**The tension**: Normalizing for writes makes reads slow. Denormalizing for reads makes writes complex. CQRS lets you optimize each independently.

### Simple CQRS (Same DB)

Even with one DB, separating command and query handlers in code clarifies intent:

```
CommandHandler: CreateOrderCommand → validates → writes to orders table
QueryHandler: GetOrderSummaryQuery → reads from orders_summary_view (denormalized)
```

### Full CQRS (Separate DB)

```
                Write DB (PostgreSQL, normalized)
                     ↓ CDC / events
          ┌──────────┼────────────────┐
          ↓          ↓                ↓
     Order Read   Dashboard Read   Mobile Read
     (PostgreSQL) (Elasticsearch)  (Redis)
```

**Eventual consistency**: Read models lag behind write model by milliseconds to seconds. Must communicate this in the UI.

### Read Model (Projection)

A read model is a pre-computed, denormalized view optimized for specific queries.

```sql
-- Read model: order_summary_view (no joins at query time)
{
  order_id: "ord_abc",
  user_name: "Alice",          -- denormalized from User
  user_email: "alice@...",     -- denormalized from User
  item_count: 3,               -- computed
  total: 59.99,
  status: "shipped",
  last_updated: ...
}
```

When an event arrives (e.g., `OrderShipped`), update the read model projection:
```python
def on_order_shipped(event):
    db.execute("UPDATE order_summary SET status='shipped' WHERE order_id=?", event.order_id)
```

## Event Sourcing

### The Core Idea

Instead of storing current state, store the **sequence of events** that produced it. Current state is derived by replaying events.

```
Traditional:
  orders table: { id: 1, status: "shipped", total: 59.99, updated_at: ... }
  (history lost)

Event Sourcing:
  events table:
    { type: "OrderPlaced",    time: T1, data: {items: [...], total: 59.99} }
    { type: "PaymentMade",    time: T2, data: {amount: 59.99} }
    { type: "OrderShipped",   time: T3, data: {tracking: "1Z999..."} }
  
  Current state = replay(events) → { status: "shipped", total: 59.99, tracking: "1Z999..." }
```

### The Event Store

An append-only log of all events, partitioned by aggregate (entity).

```
Stream: "order-abc123"
  [OrderPlaced, ItemAdded, CouponApplied, PaymentCompleted, OrderShipped]
  version: 5

Stream: "order-xyz789"
  [OrderPlaced, OrderCancelled]
  version: 2
```

Each event has: aggregate ID, sequence number (version), event type, timestamp, payload.

### Rebuilding State (Aggregate)

```python
class OrderAggregate:
    def __init__(self, events):
        self.status = None
        self.items = []
        self.total = 0
        for event in events:
            self.apply(event)

    def apply(self, event):
        if event.type == "OrderPlaced":
            self.status = "pending"
            self.items = event.data["items"]
            self.total = event.data["total"]
        elif event.type == "PaymentCompleted":
            self.status = "confirmed"
        elif event.type == "OrderShipped":
            self.status = "shipped"
            self.tracking = event.data["tracking"]
```

### Snapshots

Replaying thousands of events per request is slow. Periodically save a snapshot of the aggregate state. On load: restore from latest snapshot + replay only events after it.

```
Events 1–100 → Snapshot at version 100
Events 101–150 → New events

On load: restore snapshot(v100) + replay events 101–150
Instead of: replay all 150 events
```

### Benefits of Event Sourcing

1. **Complete audit log**: Every state change is recorded with full context — who, what, when, why.
2. **Temporal queries**: "What was the order state at 3pm last Thursday?"
3. **Replay and rebuild**: Rebuild any derived data by replaying events. Fix bugs by replaying with corrected logic.
4. **Event-driven integration**: Events are ready to publish to other services — no need for CDC.
5. **Debugging**: Reproduce bugs exactly by replaying the same sequence of events.

### Challenges

1. **Eventual consistency**: Read models are updated asynchronously.
2. **Event schema evolution**: Events are permanent; changing schema is hard. Use versioned schemas or upcasters.
3. **Querying**: Can't query across aggregates without a read model. Complex ad-hoc queries need a separate query store.
4. **Learning curve**: More complex than CRUD; overkill for simple domains.

### Upcasting (Schema Migration)

When an event schema changes, convert old events to new schema at read time:

```python
def upcast(event):
    if event.type == "OrderPlaced" and event.version == 1:
        # v1 had "price", v2 renamed to "total"
        event.data["total"] = event.data.pop("price")
        event.version = 2
    return event
```

## CQRS + Event Sourcing Together

They complement each other but are independent:
- CQRS without event sourcing: normal writes, separate read models
- Event sourcing without CQRS: store events, rebuild state, single model
- Together: write side uses event sourcing; events fan out to build multiple read models

```
Command → Aggregate (validates) → Event(s) → Event Store
                                       ↓
                              Event Publisher
                               ├──> Read Model 1 (PostgreSQL)
                               ├──> Read Model 2 (Elasticsearch)
                               └──> External Services (via Kafka)
```

## When to Use (and When Not To)

**Use CQRS when**:
- Read and write performance characteristics are very different
- Multiple specialized read views are needed
- Read/write teams scale independently

**Use Event Sourcing when**:
- Audit trail is a core requirement (finance, healthcare, legal)
- Business needs temporal queries (what was the state at time T?)
- Debugging and replay are important

**Don't use when**:
- Simple CRUD domain; adding complexity for no gain
- Strong consistency for reads is required (eventual consistency not acceptable)
- Team is not familiar with the patterns (high operational complexity)

## Interview Tips

- CQRS and Event Sourcing are often mentioned together but are independent patterns — clarify which you're recommending and why.
- Mention the eventual consistency trade-off immediately and how you handle it in the UI.
- Snapshots are required for event sourcing at scale — don't leave them out.
- Real-world users: Axon Framework (Java), EventStore DB, Marten (C#), EventBridge Pipes (AWS).
- Audit log requirement → event sourcing. Multiple read models needed → CQRS. Both → use both.
