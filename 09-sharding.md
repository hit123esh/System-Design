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

## 2. Technical — definitions, types & trade-offs

**Definition:** Database sharding is horizontal partitioning of a dataset across multiple independent database instances. Each shard owns a subset of records, spreading storage, read and write capacity. Replication creates copies of records for availability, not different subsets.

### Sharding strategies
| Type | How placement works | Advantages / limitations |
| --- | --- | --- |
| Range-based | Assign ranges of key values (e.g. IDs 1–1M) | Efficient range queries; skew and sequential-write hotspots. |
| Hash-based | Hash a shard key to a bucket/shard | Distributes distinct keys; range queries fan out. Modulo changes cause remapping. |
| Directory-based | Lookup table maps keys/ranges to shards | Flexible movement and tenant placement; directory availability and consistency are critical. |
| Geography/tenant-based | Place data according to location or tenant | Locality and isolation; uneven geographic/tenant demand can create skew. |

### Technical terminology
| Term | Definition |
| --- | --- |
| Horizontal partitioning | Split rows into subsets using a key; sharding distributes those subsets across instances. |
| Vertical partitioning | Split tables by columns or groups of related tables; not the same as vertical scaling. |
| Shard key | Attribute used to decide data placement and route queries. Choose high cardinality, locality and balanced read/write frequency. |
| Cardinality / skew | Number of distinct values / uneven distribution of records or workload. High cardinality helps but doesn't guarantee balance. |
| Data locality / co-location | Place records usually accessed together (e.g. user and orders) in the same shard. |
| Hot shard / hot key | One shard/key receives disproportionate traffic or storage and limits performance. Mitigate with key redesign, further partitioning or hot-data replicas/cache. |
| Shard router / metadata | Component and ownership map determining which shard(s) have the requested data. |
| Scatter-gather | Fan a query out to multiple shards and merge results; cost, partial failures and tail latency increase. |
| Cross-shard join | Join data from different shards; requires data movement/coordination, so colocate frequent joins or use denormalized/materialized views. |
| Global secondary index | Additional cross-shard mapping for lookups by a non-shard key; adds storage and update-consistency costs. |
| Cross-shard transaction | Atomic changes across shards, e.g. transfer between users; distributed transaction/coordination increases cost. A saga compensates steps rather than providing atomicity. |
| Resharding / rebalancing | Change shard count or placement; copy data, capture ongoing writes, validate, atomically cut over ownership and retire old copies. |
| Consistent hashing | Minimizes key remapping compared with modulo hashing (ideal addition of a fourth node moves about 25%, versus ~75% with modulo). |
| Per-shard replication | Each shard has replicas of its own subset. Another shard cannot automatically answer queries for a failed shard's records. |

**Capacity example:** A single primary sustains 25k writes/sec; demand is 100k. Four perfectly balanced shards are a theoretical minimum; leave headroom for hotspots, replication and failures. Read replicas alone do not increase ordinary single-primary write capacity.

**Takeaway:** Optimize access patterns first. Shard when sustained storage or write capacity exceeds one instance; choose a shard key to minimize cross-shard work and design safe migrations and failover.
