# 07 — Event-Driven Architecture (EDA)

## 1. What is event-driven architecture?

Event-driven architecture is an architectural pattern where components perform work in response to events and may publish additional events. An event represents a fact that has already happened, often a change in business state.

EDA is not synonymous with Pub/Sub or message queues. Those are communication mechanisms used to implement event-driven flows. An architecture can use synchronous calls and events together.

## 2. Commands, events and queries

| Type | What it means | Example |
| --- | --- | --- |
| Command | A request to perform an action; it can be accepted or rejected | ProcessPayment |
| Event | A fact about something that already occurred | PaymentCompleted |
| Query | A request to read information without intending to change state | GetOrderStatus |

A service should publish PaymentCompleted only after payment success has actually been confirmed. Calling an event PaymentCompleted before payment succeeds misrepresents business state.

## 3. Worked example: order processing

```mermaid
flowchart TD
    U[Customer] --> O[Order service: create pending order]
    O --> E1([OrderPlaced event])
    E1 --> P[Payment service: authorize or capture]
    P -->|Confirmed| E2([PaymentCompleted event])
    P -->|Rejected| E3([PaymentFailed event])
    E2 --> F[Fulfillment service]
    E2 --> OS[Order status projection]
    E3 --> X[Order status: payment failed]
    F --> E4([OrderShipped event])
    E4 --> N[Notification service]
    E4 --> S[Order status projection]
```

A concrete commerce workflow could reserve stock before charging, authorize first and capture at shipping, or follow other business rules. The above is an illustrative prepaid-order design. Explicitly define which states and events permit fulfillment.

The order response initially may confirm only that the system accepted and stored the order. Later consumers update the order status as payment and fulfillment events occur.

## 4. EDA components and mechanics

- **Event producers:** Emit facts about state changes.
- **Event broker/log:** Makes events available to interested independent consumers.
- **Consumers:** React to events (update state, perform actions, publish new events).
- **State stores:** Preserve authoritative business state or derived views.
- **Event contracts:** Define identity, type, payload and version.

Example event:

```json
{
  "event_id": "evt-9001",
  "event_type": "PaymentCompleted",
  "order_id": "order-123",
  "payment_id": "payment-456",
  "occurred_at": "2026-12-27T10:00:00Z",
  "correlation_id": "order-123",
  "schema_version": 1
}
```

Events may carry only identifiers or include necessary data for downstream processing. Choose the payload based on consumer needs, privacy constraints, schema evolution and data ownership. An authoritative event should come from the service responsible for that fact.

## 5. Choreography vs. orchestration

### Event choreography

Each service reacts to prior events and publishes the next event when relevant. There is no single service issuing every workflow step.

```text
OrderPlaced -> Payment service -> PaymentCompleted -> Fulfillment service
```

Pros: loose coupling, independently deployable components. Cons: the full business flow may be difficult to trace or change, and cyclic dependencies can arise if boundaries are poorly designed.

### Workflow orchestration

A coordinator manages progress, sends commands, consumes results, maintains workflow state, and handles failures. Services still own their respective actions and data.

Pros: centralized visibility of workflow state and explicit failure paths. Cons: the coordinator adds a dependency, may grow complex, and must be reliable and recoverable.

Choose based on complexity, how important auditable progress and coordination are, and ownership boundaries. Both patterns can use events and durable messaging.

## 6. Eventual consistency

In distributed systems, multiple services may update their views of an order at different times. For example:

- Payment service has confirmed payment.
- Order status projection still says Processing.
- A little later, the projection processes PaymentCompleted and shows Paid.

This temporary mismatch can be acceptable for informational views, where the requirements allow a delay. Critical operations must enforce required business invariants at the authoritative decision point. For a prepaid order, fulfillment should not treat an unverified or stale status as proof of payment.

Use pending states, reconciliation and clear UX rather than claiming a background operation is complete prematurely.

## 7. Preventing invalid transitions and duplicates

A consumer should verify that the event is valid and that the intended state transition is permitted.

Example state machine:
```mermaid
stateDiagram-v2
    [*] --> PendingPayment
    PendingPayment --> Paid: PaymentCompleted
    PendingPayment --> PaymentFailed: PaymentFailed
    Paid --> Shipped: OrderShipped
```

For the illustrative prepaid flow, fulfillment starts only after a trusted payment confirmation. Persist the transition and use idempotency keys/unique constraints so repeated events do not double-ship or double-charge.

Ordering may be guaranteed only within a partition or group. Use a stable business key such as order_id where appropriate, plus event versions or explicit state validation to handle late and duplicate events. A timestamp alone does not prove global order.

## 8. Reliable event publication and processing

**Transactional outbox:** Persist a business update and its event record in one local transaction. A relay publishes pending events and retries failures. This avoids losing an event because the database commit succeeded but publishing failed; consumers still handle duplicate publications.

**Idempotency:** Process the same event ID safely, preferably with atomic updates or an external service's idempotency mechanism.

**Retries and dead-letter handling:** Retry transient failures with limits and backoff; send permanently failing events to an exception/DLQ path for inspection and controlled replay.

**Compensation:** Distributed business steps can require corrective actions when a later step fails. Example: release a stock reservation if payment fails. Compensation is an explicit business operation, not a magical rollback of every external action. The saga pattern formalizes this idea.

## 9. Event-driven architecture vs event sourcing

EDA organizes behavior around producing and consuming events. **Event sourcing** is a different persistence pattern in which the authoritative state is represented by a sequence of events and rebuilt from those events or snapshots. EDA can use ordinary databases with current state, without event sourcing.

Not all brokers retain events for replay. Retention, ordering and replay capabilities must be selected deliberately.

## 10. When to use EDA

Good candidates:
- Background tasks and independent cross-service reactions.
- Workflows that span independently owned services.
- Real-time streaming, notifications and asynchronous data projections.

Less suitable when:
- The operation needs an immediate, strongly coordinated result.
- A simple synchronous call or modular application meets requirements.
- The team cannot support tracing, schema evolution, retries and operational monitoring.

## 11. Observability

Track event IDs and correlation IDs across service logs and traces. Measure end-to-end workflow latency, lag, processing failures, retries, stale projections, and stuck states. Alert on broken business invariants, not only infrastructure symptoms.

## Interview recap

> Event-driven architecture is a pattern in which components react to facts represented by events. Pub/Sub distributes events to independent subscribers and queues distribute work. EDA reduces direct coupling and supports independent scaling, but brings eventual consistency, ordering, duplicate processing, schema and workflow-coordination challenges.

### Practice questions

1. Distinguish an event from a command.
2. How do queues and Pub/Sub relate to EDA?
3. Why might a payment status briefly differ between two services?
4. How do you prevent an order from shipping before verified payment in a prepaid workflow?
5. Why is idempotency important for event consumers?
6. Compare choreography and orchestration.
7. How does EDA differ from event sourcing?

Next: caching, cache strategies and distributed caching.

