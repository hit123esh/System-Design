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

## 2. Technical — definitions, types & trade-offs

**Definition:** Event-driven architecture (EDA) organizes services around events representing changes in business state. Producers publish facts; consumers react independently through an event broker or stream.

### Core terminology
| Term | Definition |
| --- | --- |
| Command | Intent to perform an operation, e.g. ChargePayment. Can succeed or fail. |
| Event | Immutable fact that already occurred, e.g. PaymentCompleted. |
| Query | Request for data without intending to change business state. |
| Event producer / consumer | Service publishing a fact / service consuming it and performing its own action. |
| Event broker | Routes and optionally retains messages; decouples producers from consumers. |
| Loose coupling | Producers need not know subscribers' implementation or timing; schema contracts still couple them. |
| Eventual consistency | Replicas/services can temporarily disagree but converge if updates stop and propagation succeeds. |
| State machine | Explicit allowed states and transitions, e.g. PENDING → PAID → SHIPPED. Reject invalid transitions; don't equate a queue ACK to business success. |
| Choreography | Services react to each other's events without central coordinator; flexible but harder to trace/coordinate complex flows. |
| Orchestration | A workflow coordinator directs steps, handles retries and compensations; improves visibility, requires reliable coordinator state. |
| Saga | Sequence of local transactions with compensating actions when a later step fails; compensation is a new action, not always exact undo. |
| Transactional outbox | Store the business update and pending event in one atomic DB transaction; separate publisher retries via broker. |
| Idempotent consumer / inbox | Record event IDs or operation state durably and atomically with effects to prevent duplicate business changes. |
| Correlation ID / causation ID | Correlate all events in one workflow / identify the preceding event or command that caused this event. |
| Schema versioning | Evolve event payloads compatibly so independently deployed consumers continue to understand them. |
| Event sourcing | Store the sequence of state-changing domain events as the source of truth; reconstruct current state via replay/projections. Not required for EDA. |
| CQRS | Command Query Responsibility Segregation: separate write and read models when their needs differ; often paired with projections, but not synonymous with event sourcing. |
| Observability | Logs, metrics and traces showing event age, workflow status, lag, retries and DLQ contents. |

### Synchronous vs event-driven
- Synchronous APIs: simpler immediate confirmation and direct error handling; failures and latency can propagate to callers.
- EDA: asynchronous fan-out and independent scaling; more complex ordering, duplication, consistency and tracing.
- A payment receipt must depend on PaymentCompleted, not OrderPlaced or a broker ACK.

**Takeaway:** Model events as facts, design durable publication and idempotent handlers, choose choreography or orchestration based on workflow complexity, and explicitly handle failure and compensation.
