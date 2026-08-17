# Message Queues & Event Streaming

---

## 1. Problem

Synchronous service-to-service calls create hard dependencies that break at scale:

- **Tight coupling:** If the downstream service (email sender, inventory updater) is slow, the caller blocks. If it crashes, the caller fails.
- **No buffering:** A traffic spike sends 10,000 requests/second to a service that can only handle 1,000. The excess fails.
- **No fan-out:** To notify 10 services of a new order, you'd make 10 synchronous HTTP calls — each a failure point.
- **Retry complexity:** Failed synchronous calls must be retried by the caller, which adds complexity and can cause duplicates.
- **No durability:** If the order service crashes after creating an order but before notifying inventory, the notification is lost permanently.
- **Ordering guarantees:** Some workflows require messages to be processed in order (per entity). Synchronous calls don't guarantee this.

---

## 2. Solutions

### Solution A — Point-to-Point Queue (Task Queue)

One producer writes messages to a queue. One consumer (or competing consumers from one group) reads and processes each message once.

```
Order Service → [order_created queue] → Payment Worker
                                          (one worker claims each message)
```

**Use for:** Task distribution, job queues, work that must happen exactly once (email sending, payment processing).

### Solution B — Publish/Subscribe (Pub/Sub)

One producer publishes to a topic. Multiple independent consumer groups each receive every message.

```
Order Service → [order_created topic]
                    ├──> Inventory Consumer Group (reserves stock)
                    ├──> Notification Consumer Group (sends email)
                    └──> Analytics Consumer Group (records event)
```

### Solution C — Apache Kafka (Event Streaming)

Kafka is a distributed, durable, ordered event log. Producers append events; consumers read at their own pace with full replay support.

**Core concepts:**

| Concept | What It Is |
|---------|-----------|
| Topic | Named stream of records |
| Partition | Ordered, immutable log within a topic. Unit of parallelism. |
| Offset | Position of a message within a partition. Consumer tracks its own offset. |
| Consumer Group | Group of consumers sharing partition assignments. Each partition → one consumer. |
| Retention | Messages kept for N days regardless of whether consumed. Enables replay. |

**Partition key determines ordering:**
```
Messages with key="order:42" always → Partition 1  (ordered per order)
Messages with key="order:77" always → Partition 2  (may process concurrently)
```

**Scaling consumers:** 4 partitions = max 4 consumers per group. To scale, add partitions first, then consumers.

### Solution D — RabbitMQ (Traditional Broker)

AMQP broker with flexible routing. Producers publish to exchanges; exchanges route to queues via binding rules.

| Exchange Type | Routes On | Use |
|---------------|----------|-----|
| Direct | Exact routing key | Point-to-point |
| Fanout | All bound queues | Broadcast |
| Topic | Pattern match (`order.*.created`) | Selective fan-out |
| Headers | Message headers | Attribute-based routing |

### Delivery Guarantees

| Guarantee | Risk | When to Use |
|-----------|------|------------|
| At-most-once | Data loss possible | Metrics, logs where loss is acceptable |
| At-least-once | Duplicate delivery possible | Most cases — design consumers to be idempotent |
| Exactly-once | Overhead | Financial ledger entries, de-duplication critical |

### Dead Letter Queue (DLQ)

Messages that fail processing after N retries are moved to a DLQ. Operations team inspects, fixes the bug, replays.

---

## 3. Trade-offs

| | Kafka | RabbitMQ | SQS (AWS) |
|-|-------|----------|-----------|
| Throughput | Millions/sec | Hundreds of thousands/sec | Thousands/sec (managed) |
| Retention | Days/weeks; replayable | Until consumed | 4–14 days |
| Ordering | Per-partition | Per-queue | Per-message group (FIFO) |
| Routing | Simple (topic + partition key) | Rich (exchange patterns) | Limited |
| Replay | Yes | No | No |
| Operational complexity | High (cluster management) | Medium | Low (managed) |
| Use | Event streaming, audit log, high throughput | Task queues, complex routing | AWS-native workloads |

**Kafka trade-off:** Replay is powerful but means you must handle idempotency — same event may be processed twice by a consumer after rebalance. Design consumers to be idempotent or track processed event IDs.

**Ordering trade-off:** Kafka guarantees order within a partition. Partitioning by entity key (user_id, order_id) ensures causally related events are ordered, but cross-entity order is not guaranteed.

---

## 4. Best Industrial Approach

**Kafka** is the industrial standard for high-throughput event streaming. Used by LinkedIn (originally built it), Uber, Netflix, Airbnb, Stripe. Confluent Cloud or AWS MSK (Managed Streaming for Kafka) eliminates operational overhead.

**AWS SQS + SNS combo** for cloud-native workloads:
- SNS publishes to multiple SQS queues (fan-out pattern)
- SQS provides per-queue buffering, DLQ, visibility timeout
- Fully managed; zero operational burden
- FIFO queues for exactly-once, ordered processing

**RabbitMQ** remains relevant for complex routing requirements and legacy systems.

**Production Kafka best practices:**
- Replication factor 3 for all topics in production
- `acks=all` on producers (all in-sync replicas must confirm)
- Consumer offset committed **after** successful processing (at-least-once)
- Schema Registry (Confluent) for Avro/Protobuf schema enforcement and evolution
- Separate consumer groups per team — no shared groups across team boundaries
- DLQ + alerting on every consumer group in production
- Monitor consumer lag — lag growing = consumers falling behind; alert and auto-scale
