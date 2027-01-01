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

## 2. Technical — definitions, types & trade-offs

**Definition:** Publish/subscribe (Pub/Sub) is a messaging pattern in which publishers send events to a topic and independent subscribers receive matching events without the publisher addressing each consumer individually.

| Term | Definition |
| --- | --- |
| Publisher | Service that emits a message/event without needing to know all interested consumers. |
| Broker | Infrastructure that receives, routes and optionally stores messages/events. |
| Topic | Named logical channel grouping messages (e.g. orders). |
| Subscriber / subscription | A subscriber consumes events through an independent subscription that defines delivery and filtering. |
| Fan-out | Distribute a single published event to multiple subscriptions for independent processing. |
| Consumer group | Consumers sharing consumption within one logical subscription/group; multiple groups can independently receive the same stream. |
| Durable subscription | Retains delivery state and pending messages across disconnects, subject to configured retention. |
| Ephemeral subscription | Only receives while connected; offline subscribers may miss events. |
| Push / pull | Broker pushes messages to subscribers vs subscribers fetch at their own pace. Pull offers explicit demand control. |
| Filtering / routing key | Deliver only events matching an attribute or topic pattern, reducing unnecessary processing. |
| Retention / replay | Retain events for a defined period or size; consumers may be able to replay retained history. |
| Partition / offset | In a partitioned event stream, a partition is an ordered slice; offset identifies a consumer's position in that partition. |
| Consumer lag | Difference between available messages and processed/committed position; high lag indicates consumers cannot keep up. |
| Schema evolution | Change payload structure without breaking existing producers/consumers (e.g. add optional fields). |
| Delivery semantics | At-most-once can lose, at-least-once can duplicate, exactly-once requires bounded guarantees. Use ACKs, retries, DLQ and idempotency as appropriate. |

### Work queue vs Pub/Sub vs event streaming
| Pattern | Behavior | ShopEasy example |
| --- | --- | --- |
| Work queue | Competing workers process one logical job | Generate a report |
| Pub/Sub | Multiple independent subscriptions get matching events | Inventory, email, analytics react to order |
| Event stream | Retained partitioned log, consumer offsets and replay | Rebuild analytics from order history |

These patterns can overlap in real systems. A topic may fan out to queues, and stream partitions may support consumer groups.

**Takeaway:** Use Pub/Sub when multiple services independently react to the same event. Design for independent progress, replay/retention, schema compatibility, duplicate-safe handlers and eventual consistency.
