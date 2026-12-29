# 05 — Message Queues

## 1. Example — ShopEasy sends order emails

After order creation, the app must not wait for every email operation. It can enqueue a job for workers to process later.

```mermaid
flowchart LR
    U[Customer] --> A[Order API]
    A -->|Create order| DB[(Orders)]
    A -->|Enqueue email job| Q[(Message queue)]
    A -->|Return order response| U
    Q --> W1[Worker A]
    Q --> W2[Worker B]
    W1 -->|ACK after processing| Q
    W2 -->|ACK after processing| Q
    W1 --> E[Email service]
    W2 --> E
```

If workers are busy, the queue holds the backlog. If a worker sends the email and crashes before acknowledging the message, the broker may deliver it again. Use an idempotency key to avoid a duplicate side effect.

## 2. Technical — interview revision

- **Synchronous:** Caller waits for result; useful for immediate decisions like confirming stock.
- **Asynchronous:** Caller enqueues work; processing occurs separately; useful for emails, reports and slow jobs.
- **Producer → broker → consumer.** Queue buffers bursts, decouples services and permits independent worker scaling.
- **ACK:** Worker signals successful handling; not necessarily proof of a separate business outcome.
- **Retry/backoff:** Redelivery after failure; **DLQ** isolates poison messages after retry limits.
- **At-most-once** may lose; **at-least-once** may duplicate; exactly-once effects require coordination/idempotency.
- **Idempotency:** A repeated payment/job ID must not repeat the business effect.
- **Ordering:** Often scoped to a partition/key, not the whole system. Parallel consumers may complete out of order.
- **Transactional outbox:** Commit business state + outbound event in the same transaction; publish reliably with retries.
- **Backpressure:** Bound producer/consumer load; track backlog age, lag, retry rate, failed jobs and throughput.

**Interview line:** A queue improves resilience and absorbs spikes, but introduces asynchronous delivery, retry handling, duplicates and observability requirements.
