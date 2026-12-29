# 06 — Publish/Subscribe

## 1. Example — many services respond to an order

ShopEasy's order service publishes an `OrderPlaced` event. Inventory, analytics and notification services subscribe independently.

```mermaid
flowchart TD
    O[Order service] -->|OrderPlaced| T[Event topic]
    T --> I[(Inventory subscription)]
    T --> A[(Analytics subscription)]
    T --> N[(Notification subscription)]
    I --> IW[Inventory service]
    A --> AW[Analytics service]
    N --> NW[Notification service]
```

Analytics can go offline without stopping inventory or notifications. A durable subscription retains pending events for that service so it can catch up later. Each service acts on the event relevant to its business purpose.

## 2. Technical — interview revision

| Work queue | Pub/Sub |
| --- | --- |
| Competing consumers share work | Independent subscriptions receive copies |
| One logical job processed by a worker | Fan-out to multiple interested services |
| Good for work distribution | Good for event notifications and decoupling |

- **Topic / publisher / subscriber / subscription:** Publisher sends without knowing every consumer.
- **Durable subscriptions:** Each consumer group can catch up independently; retention policy matters.
- **Push vs pull:** Broker delivers vs consumers poll/stream at their own pace.
- Delivery semantics may be at-least-once; use idempotency, retry, DLQ and per-key ordering as appropriate.
- **Schema evolution:** Version events and preserve compatibility.
- **Event streaming:** Retained ordered partitions and replayable consumer offsets; differs from simple transient pub/sub.
- Monitor consumer lag, backlog age, retry/dead-letter rate and event delivery.

**Interview line:** Pub/Sub decouples publishers from multiple consumers, with independent processing and eventual consistency.
