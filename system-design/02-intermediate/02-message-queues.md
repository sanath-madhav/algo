# Message Queues & Event Streaming

## Why Async Messaging?

Synchronous calls couple services tightly — if the downstream service is slow or down, the caller blocks or fails. Message queues decouple producers from consumers: the producer writes a message and continues; the consumer processes it when ready.

```
Synchronous:
  Service A ──HTTP──> Service B (blocks until B responds)
  If B is slow → A is slow
  If B is down → A fails

Asynchronous (with queue):
  Service A ──message──> Queue
  Service A continues immediately
  Service B consumes from Queue at its own pace
  If B is slow → messages buffer
  If B is down → messages persist until B recovers
```

**Benefits**: Decoupling, buffering, load leveling, retry, fan-out, durability.

## Point-to-Point vs Pub/Sub

### Point-to-Point (Queue)
One producer, one consumer group. Each message processed by exactly one consumer.

```
Producer → [Queue] → Consumer (one of many workers picks it up)
```
Use for: Task queues, job processing, work distribution (email sending, image resizing).

### Publish/Subscribe (Topic)
One producer, many consumer groups. Each consumer group gets its own copy of every message.

```
Producer → [Topic] → Consumer Group A (all of A's instances see messages)
                   → Consumer Group B
                   → Consumer Group C
```
Use for: Event broadcasting, CDC (change data capture), audit logs, fan-out.

## Apache Kafka

Kafka is the dominant distributed event streaming platform. Designed for high throughput, durability, and replay.

### Core Concepts

```
                  Partition 0: [msg1][msg2][msg3]...[msgN]
Topic: "orders"   Partition 1: [msg1][msg2]...[msgM]
                  Partition 2: [msg1][msg2]...[msgK]

Producers write to partitions (by key or round-robin)
Consumer Groups read from partitions (each partition → one consumer in group)
```

- **Topic**: Named stream of records
- **Partition**: Ordered, immutable log within a topic. Unit of parallelism.
- **Offset**: Position of a message within a partition. Consumers track their offset.
- **Consumer Group**: Group of consumers sharing work. Each partition assigned to one consumer in group.
- **Broker**: A Kafka server. A cluster is multiple brokers.
- **Replication factor**: Each partition replicated to N brokers. Default 3.

### Partitioning

Messages with the same key go to the same partition → ordering guaranteed per key.

```
order_id=42 → always Partition 1 → consumer processes in order
order_id=77 → always Partition 2 → may process concurrently with order 42
```

**Partition count** determines max parallelism. 10 partitions → max 10 consumers per group.

### Kafka Consumer Groups

```
Topic with 4 partitions, Consumer Group with 2 consumers:
  P0 → Consumer 1
  P1 → Consumer 1
  P2 → Consumer 2
  P3 → Consumer 2

Consumer Group with 4 consumers:
  P0 → Consumer 1
  P1 → Consumer 2
  P2 → Consumer 3
  P3 → Consumer 4

Consumer Group with 5 consumers (one idle):
  One consumer has no partition assigned
```

### Retention and Replay

Kafka retains messages for a configurable period (e.g., 7 days) regardless of consumption. Consumers can replay from any offset.

**Use cases for replay**:
- Reprocessing data after a bug fix
- New consumer group catching up from beginning
- Rebuilding derived data stores

### Kafka Guarantees

| Guarantee | Meaning | How |
|-----------|---------|-----|
| At-least-once | Message delivered at least once; may duplicate | Default; consumer commits offset after processing |
| At-most-once | Message delivered at most once; may lose | Commit offset before processing |
| Exactly-once | Delivered exactly once | Kafka transactions + idempotent producers |

Exactly-once adds overhead; design for idempotency instead where possible.

## RabbitMQ

A traditional message broker. Better for complex routing, short-lived messages, and per-message acknowledgment.

### Concepts
- **Exchange**: Receives messages from producers; routes to queues based on routing rules
- **Queue**: Holds messages until consumed
- **Binding**: Rule connecting an exchange to a queue (routing key, pattern)

### Exchange Types

```
Direct Exchange: Routes to queue matching routing key exactly
  key="order.created" → "order-processing" queue

Fanout Exchange: Routes to ALL bound queues (broadcast)
  → notification queue
  → analytics queue
  → audit queue

Topic Exchange: Pattern matching (wildcard)
  key="order.*.created" matches "order.uk.created", "order.us.created"

Headers Exchange: Routes based on message headers (not routing key)
```

## Kafka vs RabbitMQ

| | Kafka | RabbitMQ |
|-|-------|----------|
| Throughput | Very high (millions/sec) | High (thousands/sec) |
| Message retention | Persistent log (days/weeks) | Until consumed (or TTL) |
| Replay | Yes | No (once consumed, gone) |
| Ordering | Per-partition | Per-queue |
| Routing | Simple (topic/partition) | Complex (exchanges, patterns) |
| Consumer model | Pull (poll) | Push (or pull) |
| Use case | Event streaming, high throughput, replay | Task queues, complex routing, RPC |

## Message Delivery Patterns

### Dead Letter Queue (DLQ)
Messages that fail processing after N retries are moved to a DLQ for inspection.

```
Consumer fails to process message → retry 3 times → move to DLQ
Ops team inspects DLQ → fix bug → replay or discard
```

### Competing Consumers
Multiple consumers on the same queue compete to process messages. Automatic load balancing.

### Priority Queue
Messages assigned a priority; higher priority processed first.

### Delayed Messages
Schedule message delivery in the future. E.g., "send reminder email in 24 hours."

### Request-Reply (RPC over Queue)
Producer sends message with `reply_to` header; consumer processes and sends response to reply queue. Synchronous-feeling over async transport.

## Backpressure

When consumers are slower than producers, the queue fills up. Handle with:
- **Throttling**: Slow down producer when queue is full
- **Auto-scaling**: Add more consumer instances
- **Dropping**: Discard low-priority messages under extreme load
- **Circuit breaker**: Stop sending to overwhelmed downstream

## Interview Tips

- Lead with the WHY: what problem does the queue solve? (Decoupling, buffering, fan-out, durability)
- Kafka vs RabbitMQ: Kafka for high-throughput streaming + replay; RabbitMQ for task queues + complex routing.
- Ordering: Kafka guarantees order per partition; design your partition key to ensure causally related events go to the same partition.
- Exactly-once is hard — prefer idempotent consumers with at-least-once delivery.
- DLQ is a required operational component — always mention it.
- Consumer groups scale consumers independently from producers — this is a key design affordance.
