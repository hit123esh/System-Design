# 08 — Caching & Cache Strategies

## 1. Example — thousands of customers browse the same product

Without caching, every request queries ShopEasy's database. With caching, the first miss loads a product; later hits reuse it.

**Reading a product (cache-aside)**

```mermaid
flowchart TD
    A["Customer opens product #123"] --> B["App checks shared cache"]
    B --> C{"Cached and fresh?"}
    C -->|YES: Cache hit| D["Return cached price: ₹500"]
    C -->|NO: Cache miss| E["App queries database"]
    E --> F["Database returns price: ₹500"]
    F --> G["App stores price in cache with TTL"]
    G --> H["Return price: ₹500"]
    classDef hit fill:#14532d,stroke:#4ade80,color:#ffffff
    classDef miss fill:#78350f,stroke:#fbbf24,color:#ffffff
    classDef decision fill:#1e3a8a,stroke:#93c5fd,color:#ffffff
    class C decision
    class D hit
    class E,F,G,H miss
```

**Green = fast path (no database query). Amber = cache miss (one database query).** TTL is the time a cached value is treated as fresh.

**When the price changes (cache invalidation)**

```mermaid
flowchart TD
    A["Admin changes product price to ₹600"] --> B["Update database and commit"]
    B --> C["Invalidate old ₹500 cache entry"]
    C --> D["Next read misses and caches ₹600"]
    classDef update fill:#1e3a8a,stroke:#93c5fd,color:#ffffff
    classDef stale fill:#78350f,stroke:#fbbf24,color:#ffffff
    classDef fresh fill:#14532d,stroke:#4ade80,color:#ffffff
    class B update
    class C stale
    class D fresh
```

If the price changes to ₹600 but an old entry still contains ₹500, customers see stale data. Invalidate the entry after the DB commit. Revalidate critical price and stock at checkout.

If many customers miss one popular key together, single-flight lets one worker fetch it while others wait or use an allowed stale value.

## 2. Technical — definitions, types & trade-offs

**Definition:** A cache is a faster temporary storage layer that keeps reusable data or computations close to their consumers to reduce latency and origin load. The source of truth remains authoritative.

### Read and write patterns
| Strategy | How it works | Trade-off |
| --- | --- | --- |
| Cache-aside (lazy loading) | Application checks cache; on miss reads DB and populates cache | Simple and demand driven; first access slow; invalidation races. |
| Read-through | Cache abstraction fetches origin on miss | Centralized loading; cache layer must understand source. |
| Write-through | Updates authoritative storage and cache synchronously before confirming success | Fresh reads when successful; added write latency; dual writes still need failure handling. |
| Write-back / write-behind | Accepts a write into buffered cache, persists asynchronously | Fast writes; pending data may be lost without durable buffering; eventual consistency. |
| Write-around | Write DB directly; invalidate affected cache entry if present | Avoids filling cache with rarely read data; subsequent read may miss. |

### Technical terminology
| Term | Definition |
| --- | --- |
| Cache hit / miss | Requested usable entry exists / no usable entry exists, so load origin. Cache errors are distinct from ordinary misses. |
| Hit ratio | Hits divided by total cache lookups; high ratio usually reduces DB load. |
| TTL (time to live) | Time an entry remains eligible as fresh; expiry is not necessarily immediate physical deletion. |
| Cache key | Stable identifier for a value; canonicalize query/filter combinations, version and authorization scope. |
| Local vs distributed/shared cache | Local RAM/disk avoids network trips but instances have separate values; shared cache serves multiple instances with network and availability costs. |
| L1/L2 caching | Multiple levels, e.g. fast local L1 then shared L2. More hits, but harder coherence/invalidation. |
| Cache invalidation | Delete or refresh stale entries after data changes; use TTL, events or versioned keys. Commit DB first; account for races and invalidation failure. |
| Cache coherence / staleness | Whether copies observe compatible values; stale data is older than permitted or current source state. |
| Cache stampede / dogpile | Many concurrent misses of one hot key overwhelm origin. |
| Single-flight / request coalescing | One caller refreshes a key; others await or reuse the result. Distributed locks need leases and safe release. |
| Cache avalanche | Many keys expire together or cache outage pushes a surge toward DB. TTL jitter staggers expirations; failover, rate limits and bounded concurrency protect origin. |
| Cache penetration | Repeated requests for nonexistent keys bypass cache and hit DB. Cache safe negative results briefly or use a Bloom filter (probabilistic membership test). |
| Stale-while-revalidate | Serve an allowed stale value while refreshing in background; enforce a hard maximum age and don't use stale data for critical decisions that require freshness. |
| Cache warming / prefetching | Populate likely requests before demand; useful after deploy or dataset refresh. |
| Cold cache / lazy load | First access has no cached data; fetch only requested data on demand. |
| Eviction / expiration | Eviction frees limited capacity; expiration marks an entry invalid/freshness-ended based on TTL. |

### Eviction policies
| Policy | Removes | Useful when |
| --- | --- | --- |
| LRU (least recently used) | Least recently accessed entry | Recently used entries likely to be requested again |
| LFU (least frequently used) | Lowest access frequency (often aged counts) | Stable popular items |
| FIFO (first in, first out) | Oldest inserted entry | Simple predictable policy without tracking accesses |
| Random | Random eligible entry | Low metadata overhead |

**Failure handling:** Replication/failover protects shared cache availability; sharding spreads cache capacity and throughput. Bound fallback DB traffic and use timeouts/circuit breakers because cache failure can trigger an origin overload. Revalidate price/stock at checkout.

**Takeaway:** Choose the cache pattern and key design, specify freshness and eviction separately, reduce coordinated misses, keep the authoritative DB safe.
