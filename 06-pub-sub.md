# 06 — Publish/Subscribe (Pub/Sub)

## 1. The problem: one event, many interested services

Imagine an e-commerce application. After an order is accepted, multiple services need to react:

- Inventory may update stock (depending on when reservation occurs).
- Notification sends a confirmation.
- Analytics records the order for reporting.
- Fulfillment starts its own workflow if required.

Direct calls from Order Service to each service make it responsible for knowing those services, handling their failures, and managing integration changes. If the actions don't need to complete before the order is accepted, publishing an event can decouple them.

## 2. What is Pub/Sub?

The **publish/subscribe** model allows publishers to publish messages to a logical channel (usually called a topic). Subscribers express interest through subscriptions. The broker makes the published messages available to each relevant independent subscription.

```mermaid
flowchart TD
    O[Order Service: Publisher] --> T[Topic: OrderPlaced]
    T --> I[Inventory subscription]
    T --> N[Notification subscription]
    T --> A[Analytics subscription]
    I --> IW[Inventory workers]
    N --> NW[Notification workers]
    A --> AW[Analytics workers]
```

This is called **fan-out**: one published event can be delivered to multiple independent subscriptions.

- **Publisher:** Produces events without needing to know the identity of every subscriber.
- **Topic:** Logical channel for related messages.
- **Subscription:** Represents a consumer's interest in a topic and may have its own delivery state, retry policy or filters.
- **Subscriber/consumer:** Processes messages from a subscription.
- **Broker:** Accepts messages and handles routing/delivery according to its configuration.

A subscriber service may have multiple worker instances competing on its own subscription. It is the independent subscriptions, not necessarily every worker instance, that receive a logical copy.

## 3. Walkthrough: OrderPlaced

Example message payload:

```json
{
  "event_id": "evt-3001",
  "type": "OrderPlaced",
  "order_id": "order-123",
  "occurred_at": "2026-12-27T10:00:00Z",
  "schema_version": 1
}
```

1. Order Service validates the request and durably stores the order.
2. It publishes an OrderPlaced event (a transactional outbox can help coordinate the database commit and event publication).
3. The broker routes the event to relevant subscriptions.
4. Inventory, Notification and Analytics process their own copies independently.
5. Each acknowledges successful processing according to its own subscription's delivery semantics.

Adding a new Reporting subscription doesn't require Order Service to directly call a Reporting API. However, event schemas and their semantics still form a contract between publisher and subscribers.

## 4. Message queue vs. Pub/Sub

```text
Work queue:       Producer -> Queue -> one of Worker A/B/C
Pub/Sub:          Publisher -> Topic -> Subscription A -> workers
                                    -> Subscription B -> workers
                                    -> Subscription C -> workers
```

| Feature | Work queue | Pub/Sub |
| --- | --- | --- |
| Main objective | Distribute tasks among workers | Broadcast events to independent interested consumers |
| Typical receiver | One successful handler per job | One logical copy per relevant independent subscription |
| Scaling | Add workers to a queue | Add subscribers or scale workers within a subscription |
| Example | Generate one invoice | Inform inventory, notification and analytics of an order |
| Failure isolation | Workers share queue backlog | Subscribers can have independent backlogs and retries |

Neither model automatically guarantees exactly-once processing; redelivery may occur. A Pub/Sub broker may implement subscriptions using queues or retained logs.

## 5. Subscriber failure and durable subscriptions

Suppose Analytics is offline temporarily.

With durable delivery and adequate retention, its subscription can build a backlog while Inventory and Notification continue independently. When Analytics recovers, it can catch up subject to processing capacity and retention limits.

Not all Pub/Sub systems retain messages for disconnected clients. In ephemeral pub/sub, messages published while a subscriber is offline may be lost. Choose durability, acknowledgement semantics, retention and disaster recovery based on requirements.

A shared broker outage, resource exhaustion, or tightly coupled subscriber business rules can still affect multiple services. Isolation must be designed and measured, not assumed.

## 6. Push vs. pull

- **Push:** Broker delivers messages to a subscriber endpoint. Convenient for webhooks, but subscribers must handle incoming bursts, retries, authentication and availability.
- **Pull:** Subscribers request or stream messages from the broker, often allowing control over processing concurrency and backpressure.

The available modes depend on the broker.

## 7. Ordering, retries and idempotency

Multiple subscribers can process the same event at different speeds. There is usually no guarantee that Notification finishes before Analytics.

- Use stable event IDs and idempotent consumers to handle duplicates.
- If per-order sequencing matters, use order_id as a routing/grouping key where the broker supports scoped ordering and validate state transitions in consumers.
- Use bounded retries, dead-letter handling and alerting for failed events.
- Define retention carefully; a subscriber offline beyond the retention window may need replay from a durable source or reconciliation.
- Do not publish unnecessary sensitive data; keep payloads compatible with authorized consumers.

### Schema evolution

Consumers may run older versions while publishers are upgraded. Prefer compatible changes such as adding optional fields; use versioned schemas when necessary. Test compatibility and communicate breaking changes before deployment.

## 8. Event streaming vs. traditional Pub/Sub

Pub/Sub describes distribution semantics. Some brokers store messages per subscription until acknowledged or expired. Event streaming systems often retain an ordered append-only log (typically ordered within partitions) and track consumer offsets, which can support replay and multiple consumer groups.

A traditional work queue, a Pub/Sub broker, and a streaming platform have overlapping capabilities. Select the particular design for retention, delivery, ordering, replay, throughput and cost rather than assuming features from the name alone.

## 9. When to use Pub/Sub

Use Pub/Sub when:
- Multiple independent services must react to the same event.
- New consumers should be added with minimal publisher changes.
- Consumers can tolerate asynchronous processing and possible delay.
- Independent scaling and failure handling are beneficial.

Prefer a direct call when the caller needs an immediate result or business validation must complete before responding. Pub/Sub does not make every operation asynchronous by default.

## 10. Trade-offs and observability

- Eventual consistency: different consumers may reflect an update at different times.
- Debugging requires tracing events across components; propagate correlation IDs.
- Duplicate processing, out-of-order events and schema changes require disciplined handling.
- Broker and subscriber infrastructure adds operational cost.

Track publication errors, message age and lag per subscription, retry counts, dead-letter messages, throughput and end-to-end processing latency. Measure each independent subscription rather than relying on aggregate metrics alone.

## Interview recap

> Pub/Sub is an asynchronous communication model in which publishers publish to a topic, and each independent interested subscription receives the event. It decouples publishers from subscribers and supports fan-out, but durable delivery, retries, ordering, idempotency and schema contracts need explicit design.

### Practice questions

1. Why can't two competing workers on one work queue be assumed to each receive the same job?
2. How do you broadcast OrderPlaced to three independent services?
3. What happens if Analytics is offline, and how does durability affect the answer?
4. What is the difference between push and pull subscriptions?
5. Why should subscribers use idempotency even with a stable event ID?
6. What happens if a publisher changes an event schema without checking existing consumers?

Next: event-driven architecture.

