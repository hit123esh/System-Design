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

The composite index is sorted by user first, date second. Searching only by date generally cannot use this index as effectively. Indexes reduce how much data a query needs to inspect, while replicas and sharding address the capacity of the machines that execute those queries. A query fetching 99% of rows might be faster with a scan than an index.

## 2. Technical — definitions, types & trade-offs

**Definition:** A database index is an auxiliary data structure that helps find records without scanning the entire table. Query optimization chooses efficient access paths, join orders and execution methods to reduce CPU, I/O, memory and network cost.

### Index types
| Type | Definition / best use |
| --- | --- |
| B-tree / B+ tree | Balanced multiway search tree storing sorted keys; B+ trees store data references in leaves, usually linked. Efficient equality, range and sorted scans; shallow tree reduces page I/O. |
| Hash index | Maps key to bucket using a hash. Good for equality; not naturally ordered, so unsuitable for range/sort by itself. |
| Composite (multi-column) index | Ordered by multiple fields (e.g. user_id, created_at). Typical B-tree seeks exploit a leading/leftmost prefix; equality then range is a common pattern. |
| Unique index | Enforces uniqueness of indexed values, subject to DB null semantics; also accelerates lookup. |
| Clustered / non-clustered index | Clustered storage organizes table rows by an index key (implementation dependent); non-clustered is a separate structure referencing rows. |
| Covering index | Contains all columns needed by a query, potentially reducing table lookups; database visibility rules can still matter. |
| Partial / filtered index | Index only rows matching a predicate, e.g. active orders; saves space but only helps compatible queries. |
| Full-text / inverted index | Maps terms to matching documents/rows, useful for natural-language search. |
| Bitmap index | Represents matching rows using bitmaps; useful for low-cardinality analytical filters, depending on engine and update workload. |

### Query optimization terminology
| Term | Definition |
| --- | --- |
| Full table scan | Read many/all data pages; efficient when table is small or result is most rows. |
| Index seek vs index scan | Locate a selective portion of an index vs traverse a larger part of it; scan may still be faster than visiting many scattered rows. |
| Selectivity / cardinality | Fraction of rows that match a predicate / number of distinct values or rows (context-dependent). Small matching fraction often favors indexes. |
| Query optimizer / execution plan | Uses statistics and cost estimates to choose access path, join ordering and algorithms. |
| EXPLAIN / EXPLAIN ANALYZE | Inspect intended execution plan; ANALYZE generally runs the query and reports actual work/timing where supported. Beware side effects of analyzing writes. |
| Sargable predicate | Search argument a database can efficiently use with an index, e.g. date range instead of applying a function to every indexed date. |
| Predicate pushdown / column projection | Filter early at source / fetch only required columns; reduce work and network transfer. |
| Join algorithms | Nested-loop (small input/indexed lookup), hash join (often equality), merge join (sorted inputs). Optimizer chooses based on data and resources. |
| N+1 query problem | One main query followed by N individual fetches. Batch or join to reduce round trips; 101 trips × 5 ms ≈ 505 ms network overhead alone. |
| Query plan statistics | Estimated distributions and row counts; stale statistics may cause poor plans. |
| Materialized view / pre-aggregation | Store computed result or grouped totals to accelerate repeated queries; refresh introduces staleness/storage trade-off. |
| Index maintenance / write amplification | Inserts, updates and deletes must maintain indexes; additional indexes increase write work and storage. |

**Scaling limitation:** Efficient queries reduce work per operation, but cannot remove physical CPU, memory, I/O, transaction log and concurrency limits. Use read replicas for read capacity; shard for sustained write/storage limits after optimization.

**Takeaway:** Start with measured query plans and access patterns, pick selective indexes, reduce data movement and round trips, and only scale the measured bottleneck.
