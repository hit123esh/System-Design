# 08 — Caching & Cache Strategies

## 1. Example — thousands of customers browse the same product

Without caching, every request queries ShopEasy's database. With caching, the first miss loads a product; later hits reuse it.

```mermaid
sequenceDiagram
    participant A as App
    participant C as Shared cache
    participant D as Database
    A->>C: Read product 123
    alt Hit
        C-->>A: Cached product
    else Miss
        A->>D: Fetch product
        D-->>A: Price = 500
        A->>C: Store with TTL
    end
    Note over A,D: When price changes, invalidate cached entry
```

If the price changes to ₹600 but an old entry still contains ₹500, customers see stale data. Invalidate the entry after the DB commit. Revalidate critical price and stock at checkout.

If many customers miss one popular key together, single-flight lets one worker fetch it while others wait or use an allowed stale value.

## 2. Technical — interview revision

| Strategy | What happens |
| --- | --- |
| Cache-aside | App checks cache; on miss loads origin and stores result. Usually DB write then invalidate. |
| Read-through | Cache abstraction loads origin on miss. |
| Write-through | Synchronous DB + cache update; acknowledge after persistence; dual writes are not automatically atomic. |
| Write-back | Acknowledge buffered write; background persistence. Fast but durability/lag risk. |
| Write-around | Write DB directly, invalidate if needed; next read may miss. |

- **Cache hit/miss, hit ratio, TTL:** Monitor hit rate, miss latency, age, error rate, storage.
- **Cache key:** Include canonical query filters, dataset version and authorization scope. Avoid collisions.
- **Local vs shared:** Local RAM/disk is fast but separate across instances; Redis shares entries with network/availability cost.
- **Cache invalidation:** TTL, event-driven invalidation or versioned keys. Stale data and race conditions need mitigation.
- **Stampede:** Many requests miss one key. **Single-flight** coalesces; distributed lock/lease needs ownership-safe release + expiry.
- **Avalanche:** Many entries expire or cache goes down. TTL jitter spreads expiration; failure requires replica/fallback with rate limits and bounded concurrency.
- **Stale-while-revalidate:** Return stale within a hard age limit; refresh in background.
- **Cache warming / lazy loading:** Preload common queries; load uncommon data on demand.
- **Eviction:** LRU = least recent, LFU = least frequent, FIFO = oldest inserted. Eviction frees capacity; expiration controls freshness.
- Redis replication/failover improves availability; sharding distributes capacity. Avoid a cache failure overload of the origin.

**Interview line:** Cache reusable data, design keys and freshness policies, coalesce misses, and protect the authoritative database during failure.
