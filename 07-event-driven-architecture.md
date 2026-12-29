# 07 — Event-Driven Architecture

## 1. Example — ShopEasy order lifecycle

Different services act on actual business events. A receipt must not be sent before payment has succeeded.

```mermaid
flowchart TD
    O[Order placed] -->|OrderPlaced| A[Analytics records order]
    O -->|OrderPlaced| P[Payment service]
    P -->|PaymentCompleted| R[Receipt service]
    P -->|PaymentCompleted| F[Fulfillment workflow]
    P -->|PaymentFailed| X[Update order status]
    F -->|Inventory reserved + other checks| S[Shipping]
```

If payment fails, the order can exist without successful revenue. Analytics tracks order creation independently; shipping and the receipt wait for appropriate business events.

## 2. Technical — interview revision

- **Command:** Request action (ChargePayment). **Event:** Fact that happened (PaymentCompleted). **Query:** Read state.
- **EDA:** Services communicate using events; loose coupling and independent scaling.
- **Choreography:** Services react to each other's events; simple local actions, harder end-to-end visibility.
- **Orchestration:** A workflow coordinator controls steps, retries and compensations; easier visibility but coordinator dependency.
- **Eventual consistency:** Services may temporarily see different states while updates propagate.
- **State machine:** Reject invalid transitions; duplicates should be safe (idempotency).
- **Reliable publication:** Transactional outbox, broker persistence, retries; consumers store deduplication/processing state.
- **Saga:** Multi-step workflow with compensating actions when an earlier committed step must be undone.
- **Event sourcing:** Persist domain events as source of truth; not required by EDA.
- **Observability:** Correlation IDs, traces, event age, DLQ, workflow status.

**Interview line:** Model events as business facts, not queue ACKs; use durable execution and explicit state transitions to handle eventual consistency.
