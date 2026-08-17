# Saga Pattern — Distributed Transactions

---

## 1. Problem

A business operation spanning multiple microservices needs to succeed or fail atomically — but traditional ACID transactions don't cross service boundaries:

- **No 2PC in microservices:** Two-phase commit (the traditional distributed transaction protocol) requires all participants to hold locks while waiting for coordinator confirmation. At microservice scale, this means cross-service database locks — catastrophic for availability and latency.
- **Partial failures leave inconsistent data:** Order created ✓, payment charged ✓, inventory reservation fails ✗ → customer charged for stock that was never reserved.
- **Different databases per service:** Service A uses PostgreSQL; Service B uses DynamoDB. No shared transaction manager can coordinate them.
- **Network failures between steps:** A crashes after step 1 and step 2, but before step 3. The recovery path is undefined — retry step 3? Roll back steps 1 and 2? Dangerous without a framework.
- **Long-running workflows:** Some business transactions take seconds, minutes, or days (hotel booking, loan approval). You can't hold DB locks for that duration.
- **Idempotency at every step:** Network retries may re-execute steps. Without idempotency, payments are doubled, emails sent twice.

---

## 2. Solutions

### Solution A — Choreography-Based Saga

Each service listens for events and reacts independently. No central coordinator. The workflow emerges from event reactions.

**Happy path:**
```
OrderService:     creates order → emits "OrderCreated"
PaymentService:   on OrderCreated → charges card → emits "PaymentCompleted"
InventoryService: on PaymentCompleted → reserves stock → emits "StockReserved"
ShippingService:  on StockReserved → creates shipment → emits "ShipmentCreated"
OrderService:     on ShipmentCreated → marks order "confirmed"
```

**Failure path (stock unavailable):**
```
InventoryService: on PaymentCompleted → no stock → emits "StockReservationFailed"
PaymentService:   on StockReservationFailed → refunds card → emits "PaymentRefunded"
OrderService:     on PaymentRefunded → cancels order → emits "OrderCancelled"
```

### Solution B — Orchestration-Based Saga

A central saga orchestrator drives the workflow step by step and handles failures explicitly.

```python
class OrderSaga:
    def run(self, order_input):
        # Step 1
        order_id = self.call(OrderService.create, order_input)
        try:
            # Step 2
            payment_id = self.call(PaymentService.charge, order_id)
            try:
                # Step 3
                self.call(InventoryService.reserve, order_id)
                # Step 4
                self.call(ShippingService.createShipment, order_id)
                self.update_state("COMPLETED")
            except InventoryError:
                # Compensate step 2
                self.call(PaymentService.refund, payment_id)
                self.call(OrderService.cancel, order_id)
                self.update_state("CANCELLED")
        except PaymentError:
            # Compensate step 1
            self.call(OrderService.cancel, order_id)
            self.update_state("CANCELLED")
```

### Compensating Transactions

Each forward step must have a defined compensating transaction that semantically undoes it:

| Forward Action | Compensating Action | Note |
|---------------|---------------------|------|
| `createOrder` | `cancelOrder` | Full rollback |
| `processPayment` | `refundPayment` | Refund, not void — card already charged |
| `reserveStock` | `releaseReservation` | Release the hold |
| `sendConfirmationEmail` | `sendCancellationEmail` | Can't unsend — send correction |
| `createShipment` | `cancelShipment` | Only if not yet picked up |

### Idempotency Pattern

Every step stores a result keyed by idempotency key. Retries return the cached result instead of re-executing.

```python
def process_payment(idempotency_key, order_id, amount):
    existing = db.get(f"payment:{idempotency_key}")
    if existing:
        return existing  # Already processed — return previous result
    result = payment_gateway.charge(order_id, amount)
    db.set(f"payment:{idempotency_key}", result)
    return result
```

### Saga State Machine

The orchestrator persists saga state. On restart/crash, it resumes from the last known state.

```
PENDING
  → ORDER_CREATED
  → PAYMENT_PROCESSING
  → PAYMENT_COMPLETED | PAYMENT_FAILED
  → STOCK_RESERVING
  → STOCK_RESERVED | STOCK_FAILED
  → SHIPMENT_CREATING
  → COMPLETED | COMPENSATING
  → CANCELLED (terminal)
```

---

## 3. Trade-offs

| | 2-Phase Commit | Choreography Saga | Orchestration Saga |
|-|---------------|-------------------|--------------------|
| Consistency | Strong (ACID) | Eventual | Eventual |
| Availability | Low (cross-service locks) | High | High |
| Failure visibility | Coordinator logs | Distributed events | Orchestrator state |
| Debugging | Hard (lock timeouts) | Very hard (trace events across services) | Easier (central state) |
| Adding a new step | Coordinator change | New service subscribes | Orchestrator change |
| SPOF | Coordinator | None | Orchestrator (must be HA) |

**Saga vs 2PC:** Sagas trade ACID for availability. Data is temporarily inconsistent during saga execution. This is acceptable for most business workflows — but not for financial ledger entries (use event sourcing + idempotent ledger entries instead).

**Choreography scaling:** As the number of services and event types grows, the "implicit workflow" becomes impossible to reason about. 5 services × 5 event types = 25 possible reactions to trace mentally.

**Compensations are not rollbacks:** A compensation runs after the step has already committed and potentially been observed by external systems (user saw "payment processed"). Compensations are forward actions, not reverse operations — they must also be idempotent.

---

## 4. Best Industrial Approach

**Temporal.io** — the modern standard for durable distributed workflows. Write orchestration as regular code; Temporal provides durability, retry, versioning, and monitoring automatically.

```python
@workflow.defn
class OrderSaga:
    @workflow.run
    async def run(self, input: OrderInput) -> str:
        order_id = await workflow.execute_activity(
            create_order, input, start_to_close_timeout=timedelta(seconds=10)
        )
        try:
            payment_id = await workflow.execute_activity(
                process_payment, order_id, start_to_close_timeout=timedelta(seconds=30)
            )
            await workflow.execute_activity(
                reserve_stock, order_id, start_to_close_timeout=timedelta(seconds=10)
            )
            return "COMPLETED"
        except ApplicationError:
            await workflow.execute_activity(refund_payment, payment_id)
            await workflow.execute_activity(cancel_order, order_id)
            return "CANCELLED"
```

If the process crashes mid-execution, Temporal replays from the last checkpoint. No custom state machine needed.

**AWS Step Functions** — serverless saga orchestration in AWS. JSON-defined state machines; handles retries, timeouts, parallel branches. Integrates with all AWS services. Used by Amazon.com for order workflows.

**Netflix Conductor** — open-source workflow orchestration by Netflix. Task-queue based; language-agnostic; used for content encoding pipelines and business workflows.

**Axon Saga** (Java) — saga management within the Axon Framework. Pairs naturally with CQRS + Event Sourcing.

**Production checklist:**
1. Every saga step must be idempotent — test this explicitly.
2. Every saga must have a compensation for every completed step.
3. Saga state persisted durably — orchestrator crash must not lose saga progress.
4. Alert on sagas stuck in intermediate states for > N minutes (stuck saga = inconsistent data).
5. DLQ for events that fail all retries — requires human review.
6. Log every saga state transition with timestamps for debugging.
