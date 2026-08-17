# Saga Pattern — Distributed Transactions

## The Problem

A business operation often spans multiple services, each with its own database. ACID transactions don't work across service boundaries.

```
Place Order (spans 3 services):
  1. Order Service: Create order record
  2. Payment Service: Charge customer
  3. Inventory Service: Reserve stock

What if step 3 fails?
  → Order exists, payment charged, but no stock reserved
  → Data is inconsistent across services
```

A traditional distributed transaction (2-phase commit / 2PC) solves this but:
- Requires all services to support XA transactions
- Holds locks across services → high latency, low availability
- Not supported by most modern databases and cloud services

## The Saga Solution

Break the distributed transaction into a sequence of local transactions, each publishing an event or message that triggers the next step. If a step fails, run **compensating transactions** to undo completed steps.

```
Saga = local transaction + event → local transaction + event → ...
     + compensating transactions for each step (run on failure)
```

**Key insight**: Sagas achieve eventual consistency — not ACID consistency. Data may be temporarily inconsistent while the saga runs.

## Choreography-Based Saga

Each service listens for events and decides what to do. No central coordinator.

```
OrderService                    PaymentService              InventoryService
     │                               │                            │
     │ 1. Create order               │                            │
     │ → emit "OrderCreated"         │                            │
     │                               │                            │
     │               2. On OrderCreated:                          │
     │               process payment                              │
     │               → emit "PaymentProcessed"                    │
     │                               │                            │
     │                                        3. On PaymentProcessed:
     │                                        reserve stock
     │                                        → emit "StockReserved"
     │
     │ 4. On StockReserved: confirm order
     │ → emit "OrderConfirmed"
```

**Failure (step 3 fails — no stock)**:
```
InventoryService → emit "StockReservationFailed"
PaymentService: on StockReservationFailed → refund payment → emit "PaymentRefunded"
OrderService: on PaymentRefunded → cancel order → emit "OrderCancelled"
```

**Pros**: Decoupled services; no central SPOF; simple to add new services  
**Cons**: Hard to see the overall flow; difficult to debug; business logic scattered across services

## Orchestration-Based Saga

A central **Saga Orchestrator** controls the workflow. It calls each service in sequence and handles failures.

```
OrderSaga (Orchestrator):
  ┌────────────────────────────────────────────┐
  │  1. createOrder()   → OrderService         │
  │  2. processPayment() → PaymentService      │
  │  3. reserveStock()   → InventoryService    │
  │  4. confirmOrder()   → OrderService        │
  └────────────────────────────────────────────┘

On step 3 failure:
  ┌────────────────────────────────────────────┐
  │  Compensate 2: refundPayment()             │
  │  Compensate 1: cancelOrder()               │
  └────────────────────────────────────────────┘
```

**State machine** governs transitions:

```
PENDING → ORDER_CREATED → PAYMENT_PROCESSED → STOCK_RESERVED → COMPLETED
                                                    ↓ (failure)
                                          STOCK_RESERVATION_FAILED
                                                    ↓
                                          PAYMENT_REFUNDING
                                                    ↓
                                          ORDER_CANCELLED (final)
```

**Pros**: Clear workflow; centralized monitoring; easier to debug; full audit of saga state  
**Cons**: Orchestrator coupled to all services; orchestrator must be highly available

## Compensating Transactions

Each step in a saga must have a compensating transaction that semantically undoes it.

| Forward Step | Compensating Transaction |
|-------------|--------------------------|
| `createOrder` | `cancelOrder` |
| `processPayment` | `refundPayment` |
| `reserveStock` | `releaseStockReservation` |
| `sendConfirmationEmail` | Can't unsend! → send cancellation email |
| `createShipment` | `cancelShipment` |

**Not always reversible**: Some actions can't be truly undone (email sent, SMS delivered). Design compensating actions that handle these gracefully (send a follow-up message).

## Idempotency — Critical Requirement

Network retries mean a step may be called multiple times. Each step must be idempotent: calling it twice has the same effect as calling it once.

```
PaymentService.processPayment(idempotency_key="saga_abc_payment"):
  - First call: charge $59.99, return success
  - Second call (retry): detect duplicate key, return previous success (no double-charge)
```

Use a unique idempotency key per saga + step. Store processed keys with the result.

## Handling Saga Failures

### Rollback (Backward Recovery)
Run compensating transactions in reverse order for all completed steps.

```
Steps: [1✓, 2✓, 3✗]
Compensate: [3-skipped, 2-compensate, 1-compensate]
```

### Forward Recovery (Skip/Retry)
Retry the failed step, possibly with different parameters or after a delay. Skip if non-critical.

```
Steps: [1✓, 2✓, 3✗]
Retry: [3-retry-after-delay, 4, 5]  → continue if retry succeeds
```

### Manual Intervention
For steps that can't be automatically compensated, alert operations team. The saga pauses in a "waiting for manual intervention" state.

## Saga State Persistence

Orchestrator must persist saga state durably — it may run for minutes, hours, or days (long-running business processes).

```
saga_instances table:
  id: "saga_order_abc123"
  type: "OrderSaga"
  state: "PAYMENT_PROCESSED"
  started_at: ...
  data: { order_id: "abc123", payment_id: "pay_xyz" }
  version: 2  (optimistic locking)
```

On orchestrator restart, load and resume in-progress sagas.

## Tools and Frameworks

| Tool | Language | Type |
|------|---------|------|
| **Axon Framework** | Java | Orchestration (built-in saga support) |
| **NServiceBus** | .NET | Orchestration |
| **Temporal.io** | Polyglot | Durable workflow orchestration |
| **AWS Step Functions** | Cloud | Orchestration |
| **Conductor** (Netflix) | Polyglot | Orchestration |
| **Custom (Kafka + state store)** | Any | Choreography |

**Temporal.io** is a standout: workflows are written as regular code; Temporal handles durability, retry, timeout, versioning.

```python
# Temporal workflow — looks like regular code, but is durable
@workflow.defn
class OrderSaga:
    @workflow.run
    async def run(self, input: OrderInput) -> str:
        order_id = await workflow.execute_activity(create_order, input)
        try:
            payment_id = await workflow.execute_activity(process_payment, order_id)
            await workflow.execute_activity(reserve_stock, order_id)
            await workflow.execute_activity(confirm_order, order_id)
            return "COMPLETED"
        except ApplicationError:
            await workflow.execute_activity(refund_payment, payment_id)
            await workflow.execute_activity(cancel_order, order_id)
            return "CANCELLED"
```

## Saga vs 2PC

| | 2-Phase Commit | Saga |
|-|---------------|------|
| Consistency | Strong (ACID) | Eventual |
| Availability | Low (holds locks) | High |
| Performance | Low (sync, locks) | High (async) |
| Complexity | Low (DB handles it) | High (must design compensations) |
| Failure recovery | Automatic (DB) | Manual design required |
| Cross-service | Yes (XA) | Yes (API/events) |

## Interview Tips

- Saga is the canonical answer to "how do you handle distributed transactions in microservices."
- Always distinguish choreography vs orchestration and their trade-offs.
- Idempotency is non-negotiable — mention it unprompted.
- Compensating transactions are where most designs fail — walk through at least one complete failure path.
- Temporal.io is a powerful modern answer for complex saga scenarios — mentioning it differentiates your answer.
- Sagas achieve eventual consistency, not ACID — this must be acceptable to the business before choosing this pattern.
