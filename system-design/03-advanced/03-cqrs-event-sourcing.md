# CQRS & Event Sourcing

---

## 1. Problem

Traditional CRUD systems use a single model for both reads and writes. This creates irreconcilable tension at scale:

- **Read vs write model mismatch:** Normalizing data (correct for writes) means expensive JOINs at query time. Denormalizing (fast for reads) creates update anomalies on writes.
- **Multiple read shapes:** A mobile app, web dashboard, and external API all need the same data in different shapes. A single model serves none of them well.
- **No audit trail:** `UPDATE orders SET status='shipped'` destroys the previous state permanently. There's no record of what changed, when, or why.
- **Can't answer temporal questions:** "What did this order look like at 2pm last Thursday?" is unanswerable without event history.
- **Bug recovery is destructive:** Fix a calculation bug → recalculate → but the original wrong values are gone. You can't retroactively correct history you don't have.
- **Read and write scaling are coupled:** A reporting-heavy query load forces you to scale the same DB that handles writes, even though writes are rare.
- **Rebuilding derived data is impossible:** If you delete your search index, you can't reconstruct it from a current-state database without a backup.

---

## 2. Solutions

### Solution A — CQRS (Command Query Responsibility Segregation)

Separate the write path (Commands) from the read path (Queries). Each can use different models, databases, and scaling strategies.

```
Write Path (Command):
  Client → CreateOrder command → Order Write Service → PostgreSQL (normalized)
                                                              ↓ event
Read Path (Query):
  Client → GetOrderSummary → Order Read Service → Redis or Elasticsearch (denormalized)
                                                  (pre-computed for fast query)
```

**Projection building:** When write events occur, consumers update read models (projections) asynchronously.

```
OrderPlaced event → update order_summary_view (status, total, user)
PaymentCompleted → update order_summary_view (payment_status)
OrderShipped     → update order_summary_view (tracking_number, shipped_at)
```

### Solution B — Event Sourcing

Instead of storing current state, store the immutable sequence of events that produced it. Replay events to derive current state.

```
Traditional (state):
  orders table: { id:1, status:"shipped", total:59.99 }  ← history gone

Event Sourcing (events):
  event_store stream "order-abc123":
    { type:"OrderPlaced",        data:{items:[...], total:59.99} }
    { type:"PaymentProcessed",   data:{payment_id:"pay_xyz"} }
    { type:"InventoryReserved",  data:{warehouse:"US-EAST-1"} }
    { type:"OrderShipped",       data:{tracking:"1Z999..."} }

  state = replay(events)  →  { status:"shipped", total:59.99, tracking:"1Z999..." }
```

### Aggregate Rebuild

```python
class OrderAggregate:
    def __init__(self):
        self.status = None
        self.items = []
        self.total = 0

    def apply(self, event):
        match event.type:
            case "OrderPlaced":
                self.status = "pending"
                self.items = event.data["items"]
                self.total = event.data["total"]
            case "PaymentProcessed":
                self.status = "confirmed"
            case "OrderShipped":
                self.status = "shipped"
                self.tracking = event.data["tracking"]

    @classmethod
    def from_events(cls, events):
        agg = cls()
        for event in events:
            agg.apply(event)
        return agg
```

### Solution C — Snapshots (Performance Optimization)

Replaying 10,000 events per request is slow. Periodically snapshot the aggregate state. On reload: restore snapshot + replay only newer events.

```
Events 1–1000  →  Snapshot at version 1000 (saves full state)
Events 1001–1150  →  New events

Reload: restore snapshot(v1000) + apply events 1001–1150 (150 events, not 1150)
```

### Solution D — CQRS + Event Sourcing Combined

Write side uses event sourcing (append-only event log). Events fan out to build multiple read models optimized for different queries.

```
Command → Aggregate → Events → Event Store
                          ↓
                   Event Publisher
                    ├──> PostgreSQL (relational query view)
                    ├──> Elasticsearch (search index)
                    ├──> Redis (hot data cache)
                    └──> Kafka (for other services)
```

---

## 3. Trade-offs

| Pattern | Benefit | Cost |
|---------|---------|------|
| CQRS | Read/write optimized independently; multiple read shapes | Eventual consistency between write and read models |
| Event Sourcing | Complete audit log; temporal queries; replay | Querying current state requires projection; schema evolution is hard |
| Snapshots | Fast aggregate reload | Extra storage; snapshot invalidation logic |
| Combined CQRS + ES | Full power of both | High complexity; steep learning curve; overkill for simple domains |

**Event schema evolution is the hardest problem:** Events are permanent. If you rename a field in `OrderPlaced`, all historical events use the old name. Handle via:
- **Upcasters:** Convert old events to new schema at read time.
- **Schema Registry:** Enforce backward compatibility at publish time (Avro/Protobuf).
- **Never change event structure** — only add optional fields.

**Eventual consistency trade-off:** Read models lag behind write model by milliseconds to seconds. For fresh reads immediately after writes (read-your-own-writes), either tolerate the lag or query the write-side DB directly.

**When NOT to use event sourcing:** Simple CRUD domains (user settings, blog posts), small teams, tight deadlines. The complexity is only justified by its specific benefits.

---

## 4. Best Industrial Approach

**Axon Framework (Java):** The most mature CQRS + Event Sourcing framework. Handles aggregate routing, event store, sagas, projections. Used in banking and insurance.

**EventStoreDB:** Purpose-built event store. Persistent subscriptions, projections, competing consumers. The reference implementation for event sourcing.

**Marten (C# / PostgreSQL):** Turns PostgreSQL into an event store using JSONB columns. No new infrastructure — your existing Postgres becomes the event log. Used by many .NET teams.

**AWS architecture for CQRS + ES:**
```
Commands → Lambda → DynamoDB (event store, append-only)
                    ↓ DynamoDB Streams
                Lambda projections update:
                    → DynamoDB (read model tables)
                    → OpenSearch (search projections)
                    → ElastiCache (hot projections)
```

**Production best practices:**
1. Event store is append-only — never update or delete events. Treat as immutable ledger.
2. Snapshot every 100–500 events depending on aggregate complexity.
3. Use optimistic locking (expected version) to prevent concurrent writes from corrupting aggregate state.
4. Build projections idempotently — processing the same event twice must produce the same result.
5. Separate event store DB from read model DB — they have completely different access patterns.
6. All events go through Kafka for fan-out to downstream services and read model rebuilds.

**Use event sourcing for:** Fintech ledgers, order management, healthcare records, audit-critical systems. Avoid for CRUD screens, simple preferences, configuration data.
