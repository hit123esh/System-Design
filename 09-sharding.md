# 09 — Database Sharding

## 1. Example — ShopEasy outgrows one database

Even optimized queries can overwhelm a single server handling millions of orders. Split users and their orders across shards by `user_id`.

```mermaid
flowchart TD
    A[ShopEasy app] --> R[Shard router: user_id]
    R --> A1[(Shard A: users + orders)]
    R --> B1[(Shard B: users + orders)]
    R --> C1[(Shard C: users + orders)]
    A1 --> A2[(Replica A)]
    B1 --> B2[(Replica B)]
    C1 --> C2[(Replica C)]
```

All orders for the same user live together (data locality), so order history targets one shard. Searching all customers from Bengaluru may need to query every shard in parallel and merge results.

Sharding by country would overload India if 80% of customers live there. Choose a shard key based on access patterns and load balance.

## 2. Technical — interview revision

| Strategy | Advantage | Limitation |
| --- | --- | --- |
| Range | Efficient range queries | Skew, sequential insert hotspots |
| Hash | Spread distinct keys | Range queries scatter; modulo remaps |
| Directory | Flexible placement | Mapping service overhead/reliability |

- **Sharding:** Horizontal partitioning across DB instances; different shards own different records. **Replication:** Copies of those records.
- **Shard key:** Route requests; optimize locality and balanced workload. Hot keys/tenants can cause skew.
- **Resharding:** Changing %3 to %4 moves ~75% of uniform hashes; consistent hashing moves ~25% ideally. Safely copy, catch up ongoing writes, verify, cut over routing, retire old copy.
- **Scatter-gather:** Query relevant/all shards, merge results, manage tail latency and partial failures. Global secondary index may avoid fan-out for common non-shard-key lookups.
- **Cross-shard join/transaction:** Network and coordination costs; debit and credit need consistent outcome. Consider distributed transactions, durable ledger, idempotency.
- **Per-shard replicas:** Another shard cannot automatically serve missing records; replicate each shard for failover and backups separately.
- Read replicas scale reads, not ordinary single-primary writes. Sharding can spread write load; adds complexity.

**Interview line:** Optimize queries first; shard when one DB's storage or sustained write capacity is the limit. Pick a key based on locality and distribution, and plan safe migrations and failure handling.
