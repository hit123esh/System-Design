# 05 — Message Queues

## 1. Example — ShopEasy sends order emails

After order creation, the app must not wait for every email operation. It can enqueue a job for workers to process later.

```mermaid
flowchart TD
    A["Customer places order"] --> B["Order API saves order"]
    B --> C["Enqueue email job"]
    C --> D["Return order confirmation"]
    C --> E["Worker receives job"]
    E --> F["Send email"]
    F --> G["Acknowledge successful processing"]
    classDef fast fill:#14532d,stroke:#4ade80,color:#ffffff
    classDef background fill:#1e3a8a,stroke:#93c5fd,color:#ffffff
    class D fast
    class E,F,G background
```

If workers are busy, the queue holds the backlog. If a worker sends the email and crashes before acknowledging the message, the broker may deliver it again. Use an idempotency key to avoid a duplicate side effect.

## 2. Technical — definitions, types & trade-offs

**Definition:** A message queue is a communication mechanism that buffers messages or jobs between producers and consumers, allowing work to be processed asynchronously and at different speeds.

| Term | Definition |
| --- | --- |
| Producer / broker / consumer | Producer sends a message; broker stores/routes it; consumer/worker retrieves and processes it. |
| Message / payload / metadata | A message carries data (payload) and metadata such as message ID, timestamps, routing key or retry count. |
| Synchronous / asynchronous | Sync callers wait for a result; async callers hand work off and continue, often returning an accepted status or job ID. |
| Buffering / decoupling | Queue absorbs temporary demand spikes and separates producer timing from consumer timing. |
| Competing consumers | Multiple workers share a queue; each logical message is assigned to a worker, although failed deliveries can be repeated. |
| ACK / NACK | Positive ACK confirms handling; negative acknowledgment signals failure and may requeue/dead-letter. ACK after committing effect, not before. |
| Visibility timeout / lease | Temporarily hides a received message while a worker processes it; expiration permits another worker to retry. |
| Durable queue / persistent message | Queue metadata and/or messages survive specified broker restarts; persistence and replica settings affect guarantees. |
| Retry / exponential backoff / jitter | Retry transient failures after increasing delays, with randomization to avoid synchronized bursts. |
| Dead-letter queue (DLQ) | Stores messages that cannot be processed after limits or fail validation, allowing inspection and controlled redrive. |
| Poison message | Repeatedly fails, e.g. invalid payload; isolate it rather than blocking healthy work. |
| Idempotency / deduplication | Repeated processing of the same operation ID must not repeat the business effect; use durable unique keys and atomic state changes. |
| Backpressure | Limit admission or slow producers when consumers fall behind, instead of allowing unbounded overload. |
| Backlog / lag | Unprocessed work or consumer progress behind producer; monitor backlog count, oldest age, throughput and failures. |
| FIFO / ordering key | FIFO means first-in-first-out delivery where guaranteed. Parallel processing may finish out of order; use per-key partitions/serialized workers when necessary. |
| Transactional outbox | Commit business state and an outbound event record in one DB transaction, then publish the outbox reliably. Handles DB/broker dual-write gaps. |

### Delivery guarantees
| Guarantee | Meaning | Risk |
| --- | --- | --- |
| At-most-once | No retry guarantee; message processed zero or one time | Lost work |
| At-least-once | Retries aim to deliver one or more times | Duplicate processing |
| Exactly-once | One observable effect within defined system boundaries | Requires supported transactions or deduplication; external side effects require extra care |

**Takeaway:** A queue smooths spikes and permits independent worker scaling. Always design retries, durable processing, idempotency, ordering scope and failure visibility; queuing itself does not guarantee exactly-once effects.
