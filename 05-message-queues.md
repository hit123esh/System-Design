# 05 — Synchronous vs. Asynchronous Communication & Message Queues

## 1. The problem

Imagine an order application. After accepting an order, it also needs to generate an invoice and send a confirmation email. If every task runs synchronously in the original request, a slow email or invoice worker can delay the response to the user.

Not every task should be asynchronous: the API should not claim an order is accepted before its essential validation and durable recording have succeeded. For example, some businesses must authorize payment or reserve stock before confirming an order.

## 2. Synchronous communication

The caller makes a call and waits for its result before continuing along that dependency.

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Order API
    participant E as Email Service
    C->>O: Place order
    O->>E: Send email
    E-->>O: Result
    O-->>C: Order response
```

Useful when:
- The caller needs the result now.
- An immediate error or validation result must be returned.
- A straightforward dependency is adequate.

Downsides: the caller is dependent on downstream latency and availability; deadlines and retry behavior require care. Concurrent synchronous calls can reduce total waiting time but still wait for their essential results.

## 3. Asynchronous communication

The producer submits work without requiring the consumer to finish that work before it continues. The consumer processes it separately.

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Order API
    participant Q as Queue
    participant W as Worker
    C->>O: Place order
    O->>O: Validate and save order
    O->>Q: Publish email job
    Q-->>O: Broker acceptance
    O-->>C: Order accepted
    Q->>W: Deliver job
    W->>W: Send email
    W-->>Q: Acknowledge job
```

A producer may wait for the broker to confirm durable acceptance; it does not wait for the worker's final result. For a background API operation, HTTP 202 Accepted can indicate accepted but incomplete processing, with a status endpoint when appropriate.

## 4. What is a message queue?

A message queue is a communication mechanism that buffers messages or jobs so producers and consumers can operate independently.

- **Producer:** Publishes jobs or messages.
- **Broker/queue:** Accepts, stores and makes messages available according to delivery policies.
- **Consumer/worker:** Receives jobs and processes them.
- **Acknowledgement (ACK):** Signals successful handling according to the broker's acknowledgement semantics.

Example message:

```json
{
  "message_id": "email-order-123",
  "type": "SEND_ORDER_CONFIRMATION",
  "order_id": "order-123",
  "attempt": 1
}
```

Keep messages small where practical and avoid including unnecessary sensitive data. Use stable IDs for tracking and deduplication.

## 5. Why use queues?

| Benefit | Explanation |
| --- | --- |
| Decoupling | Producers need not know which worker processes a job |
| Responsiveness | Nonessential tasks can execute outside the original request path |
| Load leveling | A queue temporarily buffers traffic spikes |
| Scale workers independently | Add workers when processing capacity, downstream dependencies and partitioning allow it |
| Resilience | Durable messages can survive temporary consumer unavailability if configured correctly |

### Worked example: backlog

The producer publishes 1,000 jobs/s and workers process 600 jobs/s.

```text
Backlog growth = arrival rate - completion rate = 400 jobs/s
After 60 s of constant rates, backlog grows by 24,000 jobs.
```

If incoming traffic drops to 200 jobs/s and workers still process 600 jobs/s, the backlog drains at 400 jobs/s, taking about 60 s to clear 24,000 jobs, ignoring overhead.

A queue buys time; it does not create capacity. Sustained arrival rates above completion rates require more capacity, reducing work, applying backpressure, or changing acceptance limits.

## 6. Acknowledgements, retries and dead-letter queues

After processing succeeds, a worker acknowledges the message. Depending on the broker, the message is then removed, marked complete, or the consumer's offset advances. Some queues give workers a visibility timeout or lease; a message becomes eligible for redelivery if not acknowledged in time.

A failure can occur before work starts, during processing, or after the side effect succeeds but before acknowledgement. The last case can cause duplicate execution.

```mermaid
flowchart TD
    Q[Queue] --> W[Worker]
    W --> S{Successful?}
    S -->|Yes| ACK[Acknowledge]
    S -->|No| R{Retry limit reached?}
    R -->|No| B[Backoff and jitter]
    B --> Q
    R -->|Yes| DLQ[Dead-letter queue]
```

- Retry transient failures with bounded exponential backoff and jitter to avoid overwhelming dependencies.
- Permanent failures or repeatedly failing jobs may be sent to a dead-letter queue (DLQ), inspected, fixed and selectively replayed.
- Configure visibility timeout or processing leases appropriately; very slow jobs may need renewal.
- Monitor the DLQ and retry count. A DLQ does not fix bad messages automatically.

## 7. Delivery guarantees and idempotency

| Guarantee | Meaning | Trade-off |
| --- | --- | --- |
| At-most-once | A message can be delivered zero or one time | Messages can be lost |
| At-least-once | The broker can redeliver a message until successful acknowledgement, within configured guarantees | Duplicate deliveries are possible |
| Exactly-once | A processing effect is observed once within a specified transaction or system boundary | Usually requires coordinated state, transactional guarantees, or deduplication; does not automatically cover external side effects |

### Example: duplicate email

1. Worker A receives the job.
2. It successfully sends the email.
3. It crashes before acknowledging the queue.
4. The broker redelivers the message to Worker B.
5. Worker B could send the email again.

An **idempotent** operation has the same intended effect when repeated. Use stable message IDs and durable deduplication. For a transactional internal update, record the message ID and perform the update in the same database transaction when possible. For an external API, use its supported idempotency key, or design explicit reconciliation when atomic coordination is unavailable.

A naive in-memory set of processed IDs is insufficient across multiple workers and restarts. Also, a check-then-act sequence can race if two consumers receive the same message concurrently.

For payment operations, accidental duplicates can be costly. Use unique business operation IDs, provider idempotency, transaction constraints and reconciliation instead of assuming one delivery.

## 8. Ordering and partitions

Some queues support FIFO delivery under specified conditions. Concurrent workers, retries and multiple partitions can change completion order.

If events for one order must be processed in order, use a stable order identifier to group related events where the broker provides a per-key or per-partition ordering guarantee, and enforce valid state transitions in the consumer. Do not assume globally ordered, exactly-once processing for all broker configurations.

## 9. Producer reliability and transactional outbox

A dual-write problem occurs when an application saves an order to a database and then publishes a queue message separately. The database write may succeed while publishing fails.

A common design is a **transactional outbox**:
1. Save the order and an outbox event in the same local database transaction.
2. A relay reads pending outbox records and publishes them.
3. Track relay progress and retry failures.

The relay may publish duplicates after a crash. Consumers still need idempotent processing. The outbox helps ensure a committed business change eventually produces its event when the relay and broker are available.

## 10. Queue vs. publish/subscribe vs. event streaming

- **Work queue:** Multiple competing workers share jobs; normally one successful worker handles each job.
- **Publish/subscribe:** Every independent subscription receives a relevant message or event, enabling fan-out.
- **Event stream:** A retained ordered log (often partitioned), allowing consumers to track offsets and replay within retention limits.

A broker can support more than one messaging model. RabbitMQ and Amazon SQS are examples of brokers/services commonly used for work queues; Apache Kafka is commonly used as a distributed event streaming platform. The chosen delivery guarantees depend on the product and its configuration.

If order-created events must reach both email and invoicing, use independent queues/subscriptions or route jobs for each task. Do not assume two competing workers on a single queue each receive a copy of the same job.

## 11. Observability and backpressure

Monitor:
- Queue depth, age of the oldest pending message, arrival and processing rates.
- End-to-end processing latency, failures, retry counts, DLQ size.
- Worker utilization and downstream service saturation.

Scale consumers when capacity and dependencies allow it. If the queue cannot safely accept more work, apply admission control, rate limiting or backpressure; acknowledge that users may wait or receive retryable errors.

## 12. When not to use a queue

Avoid needless asynchronous complexity when the caller needs an immediate result, traffic is predictable, and direct calls meet reliability and latency requirements. Examples include reading a user's current account balance or immediate input validation. A queue may still be appropriate for secondary notifications, audit processing or reports.

## Interview recap

> Message queues decouple producers and consumers and buffer bursts. Workers acknowledge successful jobs; failures may trigger retries. At-least-once delivery is common, so consumers need idempotency, bounded retries, dead-letter handling and observability.

### Practice questions

1. When should an operation be synchronous instead of asynchronous?
2. Producer rate is 1,000/sec and worker capacity is 600/sec. How fast does backlog grow?
3. What happens if a worker successfully processes a job but crashes before ACK?
4. How can a consumer prevent duplicate payment side effects?
5. What is the purpose of a dead-letter queue?
6. How does a transactional outbox help with a database write and message publish?
7. How does a work queue differ from pub/sub?

Next: publisher-subscriber model and event-driven architecture.

