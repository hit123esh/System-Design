# 08 — Caching and Cache Strategies

Caching is one of the most common techniques for reducing latency and backend load. This chapter introduces the basic idea, then explores read and write strategies, consistency, failure handling, and eviction.

## 1. What problem does caching solve?

Retrieving data from a database, computing an expensive result, or calling a remote API takes time. When many requests need the same result, repeating the work is wasteful.

A **cache** is a storage layer that holds reusable data so future requests can avoid repeating a more expensive operation. It may be in process memory, on a disk, or in a separate network service such as Redis. The underlying database or authoritative service remains the source of truth.

```mermaid
flowchart LR
    C[Client] --> A[Application]
    A -->|Look up key| K[(Cache)]
    K -->|Hit| A
    A -->|Miss: fetch| D[(Database)]
    D -->|Result| A
    A -->|Store result| K
```

- **Cache hit:** A suitable entry exists and can be reused.
- **Cache miss:** The entry is unavailable, absent, expired, or unsuitable; fetch from the origin.
- **Hit ratio:** hits / (hits + misses).
- **Miss penalty:** The additional latency of fetching and potentially caching data after a miss.

Suppose 1,000 sequential requests read the same unchanged product. Without caching, the database sees 1,000 queries; with a warm cache after the first miss, it sees one origin query and 999 hits. Concurrent initial misses can still trigger multiple origin queries unless coalesced.

Example: With a 95% hit rate, a 2 ms hit and a 100 ms end-to-end miss, the illustrative mean retrieval latency is 0.95 × 2 + 0.05 × 100 = 6.9 ms. Real systems also care about p95/p99, not just averages.

## 2. Local, disk-backed and distributed caches

| Approach | Where data lives | Advantage | Limitation |
| --- | --- | --- | --- |
| In-process memory | Application process RAM | Very fast, no network call | Separate state on each process; lost on restart |
| Disk-backed cache | Files or a local persistent store | Can survive process restarts if the storage survives; less RAM pressure | Slower than RAM; scope depends on storage; concurrent access needs coordination |
| Distributed/shared cache | A network-accessible service such as Redis | Multiple instances reuse entries | Network latency; additional service, failure and consistency concerns |

A cache shared among threads or worker processes on one machine is not necessarily shared among containers on separate machines. A container filesystem may also be ephemeral. Verify the actual storage and deployment topology.

```mermaid
flowchart LR
    LB[Load balancer] --> A[Instance A]
    LB --> B[Instance B]
    LB --> C[Instance C]
    A --> R[(Shared Redis cache)]
    B --> R
    C --> R
    A --> DB[(Origin database)]
    B --> DB
    C --> DB
```

Redis is a shared data store, not an automatic database proxy. Applications or cache abstractions implement the read, write, invalidation and refresh policies.

## 3. Cache keys and freshness

A cache key must identify **exactly** the data being cached. For a product, a key could be `product:123:en-IN`. For an analytics query it could include the dataset version, date range, assignment group, sorting, pagination, schema version and relevant authorization/tenant scope.

Canonicalize the parameters (e.g., stable ordering, normalized date ranges) before serialization or hashing. Never allow different queries or different users' authorization scopes to collide. Do not cache secrets or permission-sensitive results under a common key unless they are truly shareable.

**TTL (time to live)** controls how long an entry is considered fresh. It is measured from insertion or renewal, not necessarily from the origin's last update. A 23-hour TTL does not prove data is refreshed exactly once a day. A scheduled dataset refresh or version change is often a better invalidation signal.

### Stale data and invalidation

Suppose the database price changes from ₹500 to ₹600, but the cache still contains ₹500. The same key now returns stale data.

Options:
- TTL expiration limits staleness without manual coordination.
- Invalidate the old cache entry after a successful database commit.
- Publish a committed change event so relevant cache keys can be invalidated or versioned.
- Use versioned keys when an entire dataset changes.

For correctness-critical actions (checkout stock, final price, account debits), revalidate with the authoritative service/database. A cache is an optimization, not a replacement for authoritative consistency.

## 4. Cache-aside (lazy population)

The **application** manages the cache explicitly.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application
    participant C as Cache
    participant D as Database
    U->>A: GET product 123
    A->>C: GET product:123
    alt Cache hit
        C-->>A: Cached product
    else Cache miss
        C-->>A: Not found
        A->>D: Read product 123
        D-->>A: Product
        A->>C: Store with TTL
    end
    A-->>U: Product details
```

On a write, the usual pattern is to commit the database update first, then invalidate the relevant cached entry. The next reader reloads the committed value.

```python
def get_product(product_id):
    key = f"product:{product_id}"
    value = cache.get(key)
    if value is not None:
        return value
    product = db.get_product(product_id)
    cache.set(key, product, ttl=600)
    return product

def update_product(product_id, changes):
    db.update_product_in_transaction(product_id, changes)
    cache.delete(f"product:{product_id}")
```

This is illustrative pseudocode. Production code needs error handling, authorization, cache key scoping, and coordination.

Why invalidate rather than directly update the cache? A concurrent write may arrive later in the cache than in the database. For example, A writes ₹600, B writes ₹700, B populates ₹700, and A's delayed update overwrites it with ₹600. Invalidation reduces this particular stale-overwrite race.

Invalidating alone is **not** a proof of strong consistency: a concurrent reader can read an old database snapshot and populate the cache after invalidation, or invalidation itself can fail. Depending on the required consistency, use versions, coordinated writes, durable event delivery, reconciliation, or bypass the cache for critical reads.

**Pros:** cache only requested data; straightforward fallback; easy to choose what to cache.
**Cons:** first read slower; application owns loading, cache errors and invalidation; possible stale reads.

Lazy UI loading (fetch a dashboard tab only when opened) and cache-aside (check for an existing result before fetching) are related but independent techniques.

## 5. Read-through caching

A cache abstraction handles the loading logic. The application calls the abstraction; on a miss the abstraction loads from the origin, stores the result and returns it.

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Cache abstraction
    participant D as Database
    A->>C: Get product 123
    alt Hit
        C-->>A: Cached value
    else Miss
        C->>D: Load product
        D-->>C: Result
        Note over C: Store with TTL
        C-->>A: Result
    end
```

| Cache-aside | Read-through |
| --- | --- |
| App explicitly checks and fetches | Cache abstraction fetches on miss |
| More application control | Centralized/reusable loading logic |
| App manages failure handling | Abstraction defines loading/fallback behavior |

Neither strategy automatically guarantees fresh reads. Both can support TTL, invalidation and single-flight.

## 6. Write-through caching

Write-through is a **write policy**, not a read policy. Every update synchronously reaches the backing store and the cache through a coordinated write path before success is reported.

Example: product price changes from ₹500 to ₹600.

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Cache/write layer
    participant D as Database
    A->>C: Update price to 600
    C->>D: Commit price 600
    D-->>C: Success
    Note over C: Update cached price
    C-->>A: Success
```

- Cache can reflect changes immediately after a successful update when all writers follow the protocol.
- Higher write latency than acknowledging before persistence.
- May cache data that is rarely read.
- The database write and cache update are not automatically atomic. If the cache update fails after DB commit, invalidate/retry/reconcile; design to avoid duplicate side effects.

Useful for frequently read records where fresh cached values are valuable.

## 7. Write-back / write-behind caching

An update is acknowledged after it reaches the cache or buffered write layer. A background process persists it to the database later.

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Cache/buffer
    participant W as Background worker
    participant D as Database
    A->>C: Increment view count
    C-->>A: Accepted
    Note over C,W: Pending write
    W->>C: Read pending changes
    W->>D: Batch persist
    D-->>W: Commit
```

Example: after 50 page views, a count of 100 becomes 150 immediately in the buffer, while the database still contains 100. The worker later persists 150 (or applies a durable, idempotent aggregate of increments). Batching can reduce 50 writes to one.

**Pros:** lower perceived latency; batching/coalescing; less database load.
**Cons:** pending updates may be lost if acknowledged before durable persistence; database may lag; retries, ordering, deduplication, backpressure and crash recovery need care. A durable queue or write-ahead log can protect acknowledged updates, but introduces its own operational trade-offs.

Useful for counters or analytics tolerating delayed persistence. For bank balances, commit authoritative transactions durably before reporting success; never use stale cached balances for debit authorization.

### Comparison

| Policy | Main operation | When origin is fetched/updated | Main trade-off |
| --- | --- | --- | --- |
| Cache-aside | Read | App reads origin on miss | Application manages miss and invalidation |
| Read-through | Read | Cache abstraction reads origin on miss | Reusable abstraction, loading policy required |
| Write-through | Write | Synchronous persistence | Fresh cache after successful write, slower write |
| Write-back | Write | Asynchronous persistence | Fast acknowledgement, lag and durability risk |
| Write-around | Write | Direct database update; invalidate cache if needed | Avoid caching rarely read writes, next read may miss |

Read and write policies can be combined; e.g., read-through reads and write-through writes.

## 8. Cache stampede, avalanche and failure handling

**Stampede (thundering herd):** Many concurrent requests miss the same hot key and all try to fetch it.

**Single-flight:** Coalesce requests for a key. One worker performs the expensive operation; other requests wait for or reuse the result. Store the result before unblocking waiters, and handle exceptions and timeouts.

Within one process, a per-key mutex/future can work. Across multiple instances, coordination must be distributed (e.g., a lease/lock in a shared service). Recheck the cache after acquiring the lock; use a bounded expiry, unique ownership token and safe release, timeouts, and where correctness matters, version checks or fencing. An expired lease can permit overlapping refreshes, so do not assume locks alone establish exactly-once execution.

**Cache avalanche:** Many entries expire near the same time, or a whole cache becomes unavailable. Requests suddenly overwhelm the origin.

**TTL jitter:** Spread expiration times across an acceptable interval instead of assigning identical expiration timestamps. For example, use 10 minutes ± a small random interval. Do not simply increase the TTL of correctness-sensitive data.

**Cache penetration:** Repeated requests for nonexistent data always miss. Short-lived negative caching or validation can reduce redundant origin queries; be careful not to suppress newly created legitimate data or mix users' permissions.

If Redis becomes unavailable, use healthy replicas or fall back to the origin with rate limits, timeouts, bounded concurrency and circuit breakers. A cache timeout is not the same as a normal cache miss, but both can trigger a controlled fallback. Longer TTLs cannot help when the cache cannot be reached. Avoid making the cache a single point of failure. Redis replication and failover improve availability; sharding distributes capacity across nodes but is not the same as replication.

## 9. Stale-while-revalidate, warming and contextual case study

**Stale-while-revalidate (SWR):** Use a soft freshness TTL and a hard retention limit.

- Fresh entry → return immediately.
- Soft-expired entry, within hard limit → return stale result now; trigger a background refresh, ideally single-flight.
- Hard-expired/missing entry → fetch fresh data or fail gracefully.
- If refresh fails, use the stale result only within the permitted retention window and expose its freshness if useful.

A simplified daily-refresh reporting example:
- The source produces new data about once a day.
- Cache expensive query results persistently with a soft TTL of approximately one day.
- Key by query parameters, filters, dataset version, and appropriate scope.
- Coalesce identical concurrent misses with single-flight.
- Use SWR if reports can tolerate bounded staleness, and set an explicit hard deadline.
- Warm the common default queries at startup so the first user avoids unnecessary waiting.
- Lazy-load less common tabs and filters on demand.
- When source refresh is detectable, invalidate or switch to a new versioned key.

The exact TTL and hard retention window should follow data freshness requirements. A 23-hour soft TTL and 46-hour hard retention could be reasonable for a noncritical daily report, but only if the business accepts that possible staleness. Avoid sharing internal data or permission-restricted query results publicly.

To scale this pattern from a single disk-backed cache to several application containers:
- Move reusable entries to a shared cache (Redis) where appropriate.
- Add distributed single-flight/refresh coordination.
- Bound origin fallback and refresh concurrency.
- Add high availability through replication and failover.
- Set memory/entry size budgets; monitor hit ratio, origin requests, refresh errors, cache age, latency and evictions.

## 10. Eviction policies

A cache has finite capacity. **Expiration** concerns validity/freshness; **eviction** removes entries because the cache needs space. An implementation may remove expired entries lazily or proactively, but an expired entry is not a fresh hit.

| Policy | Removes | Works well when |
| --- | --- | --- |
| LRU | Least recently accessed entry | Recent activity predicts future interest |
| LFU | Least frequently accessed entry | A stable set of keys remains popular |
| FIFO | Oldest inserted entry | Simplicity is more important than access pattern |
| Random | Random entry | Very low bookkeeping cost is desirable |

Example: popular dashboard filter combinations are reused regularly over a long period. LFU is a reasonable choice if popularity is stable. LRU adapts faster if users shift to new filters. LFU should account for changing popularity (e.g., decay or aging), otherwise old hot keys can occupy capacity indefinitely.

## 11. Interview checklist

1. What is the authoritative data source?
2. What data can be cached, and which reads must be fresh?
3. What is a correct key, including permission and query scope?
4. Is cache local, disk-backed or distributed?
5. Which read/write strategies fit the workload?
6. What are soft TTL, hard retention, invalidation triggers and eviction policy?
7. How are concurrent misses/refreshes coalesced?
8. What happens on cache or origin failure? Can the origin absorb a miss surge?
9. How will cache freshness, hit ratio, latency, memory and errors be measured?

### Practice questions

- A product cache shows ₹500 while the DB has ₹600. Why? How would you invalidate the key?
- How do cache-aside and read-through differ?
- Why is write-back inappropriate for acknowledging a bank transaction before durable commit?
- Redis fails. How can the application continue without overloading its database?
- How can TTL jitter prevent a cache avalanche? Why doesn't it solve an unreachable cache?
- Three containers share a Redis cache. Why is a per-process mutex insufficient to coalesce a miss across them?
- A report's source updates daily. How would you use a dataset version, soft TTL and hard retention to balance freshness and latency?
- When would you prefer LFU over LRU?

Next: content delivery networks (CDNs), which move cacheable content closer to users.
