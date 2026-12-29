# 10 — Database Indexing & Query Optimization

## 1. Example — fetch ShopEasy's latest 20 orders

A customer's order history query might scan millions of rows, filter, then sort. We want the DB to seek directly to the correct customer's newest orders.

```sql
CREATE INDEX idx_orders_user_date
ON orders(user_id, created_at DESC);

SELECT order_id, created_at, total
FROM orders
WHERE user_id = 123
ORDER BY created_at DESC
LIMIT 20;
```

```mermaid
flowchart TD
    Q[Order history request] --> I[B-tree index: user_id, created_at]
    I --> L[Matching user range sorted by date]
    L --> R[Retrieve latest 20 orders]
```

A B-tree groups sorted keys into balanced nodes with many children. A B+ tree variation uses internal separator keys and linked leaf pages, efficient for range scans.

```mermaid
flowchart TD
    B["30 | 60"] --> L[10, 20]
    B --> M[30, 40, 50]
    B --> R[60, 70, 80]
    L --- M --- R
```

The composite index is sorted by user first, date second. Searching only by date generally cannot use this index as effectively. A query fetching 99% of rows might be faster with a scan than an index.

## 2. Technical — interview revision

| Keyword | Why it matters |
| --- | --- |
| Full table scan | Reads many/all table pages; often fine for a small table or broad result. |
| B-tree / B+ tree | Balanced multiway ordered index; efficient point, range and ordered access. |
| Composite index | Multiple columns; leading columns matter for typical B-tree seeks (leftmost prefix). |
| Selectivity | Fraction of rows matching; selective filters benefit indexes most. |
| Index trade-off | Extra storage, memory, insert/update/delete work; choose based on workload. |
| EXPLAIN / EXPLAIN ANALYZE | Inspect planned operator costs; ANALYZE measures execution where supported. |
| Predicate pushdown / projection | Filter/aggregate at data source; fetch only required columns. |
| Sargable predicate | Range comparisons on indexed values can be more index-friendly than wrapping every row in a function. |
| N+1 queries | One fetch plus N separate lookups; use joins or batched queries to reduce network RTT. |
| Data locality | Co-locate related records to reduce cross-shard queries/joins. |

Illustrative 101 sequential round trips × 5 ms = 505 ms network overhead before DB work. Two batched requests ≈ 10 ms, not counting query execution.

**Scaling limit:** A good index reduces work per request but each write still needs CPU, I/O, transaction logging, index maintenance and concurrency control. If one primary saturates at 25k writes/sec and demand is 100k, balanced sharding can distribute the workload (include headroom). Read replicas alone do not solve single-primary write saturation.

**Interview line:** Measure with query plans, optimize access patterns and indexes, then scale the actual bottleneck. Never shard just to compensate for bad queries.
