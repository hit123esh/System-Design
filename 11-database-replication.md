# 11 — Database Replication

## 1. Example — ShopEasy's order history

ShopEasy writes orders to a primary database and uses replicas (copies of the same records) to serve read traffic. Applications don't write to read replicas directly; the replication process applies primary changes.

```mermaid
flowchart LR
    U[ShopEasy customer] -->|Place order| P[(Primary DB)]
    U -->|Read order history| R[(Read replica)]
    P -->|Transaction log changes| R
    P -->|Transaction log changes| R2[(Read replica 2)]
```

With asynchronous replication, the primary can confirm an order before a replica has applied it. A customer reading immediately afterwards might not see the order.

```mermaid
sequenceDiagram
    participant C as Customer
    participant P as Primary
    participant R as Replica
    C->>P: Place order #101
    P-->>C: Success
    C->>R: Read order history
    R-->>C: Order #101 missing
    P->>R: Replicate order #101
    C->>R: Read order history again
    R-->>C: Order #101 visible
```

Route the customer's recent writes' subsequent reads to the primary, or wait for a caught-up replica. If a primary fails before a committed change is replicated, that change may be lost when a stale replica is promoted.

## 2. Technical — interview revision

| Method | Advantage | Trade-off |
| --- | --- | --- |
| Synchronous | Wait for required replica acknowledgment before confirming a write | Higher latency; replica availability can affect writes |
| Asynchronous | Acknowledge primary commit without waiting for replicas | Lower write latency; replication lag and potential loss on failover |

- **Leader-follower:** Primary serves writes; replicas receive and apply its transaction log. Replicas scale reads, not ordinary single-primary writes.
- **Replication lag:** Delay before a committed change is visible on a replica. Acknowledgment may mean received, durably stored or applied, depending on configuration.
- **Read-your-writes consistency:** Route subsequent reads to primary or to a replica proven to have applied the transaction (e.g., log position). Time-based primary routing is an approximation.
- **Failover:** Detect primary failure, choose an adequately up-to-date replica, prevent the old primary from accepting writes (fencing), promote, redirect traffic and rejoin safely.
- **RPO/RTO:** Recovery point objective = acceptable data loss; recovery time objective = acceptable downtime.
- **Replication vs sharding:** Replication copies data for read scale and availability; sharding splits data to distribute capacity. Replication is not a substitute for backups.

**Interview line:** Use replication for read scalability and high availability; choose acknowledgment and read routing policies based on latency, durability and consistency requirements.
