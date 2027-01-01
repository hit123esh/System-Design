# System Design — Quick Revision

Each module has two parts: **1. Example** (simple explanation + visual diagram) and **2. Technical** (definition, types, key terminology, trade-offs and a concise takeaway).

```mermaid
flowchart LR
    C[ShopEasy customers] --> LB[Load balancer]
    LB --> A[Application servers]
    A --> K[(Cache)]
    A --> D[(Database shards + replicas)]
    A --> Q[Queue / events]
    Q --> W[Workers and subscribers]
```

| Module | Quick revision |
| --- | --- |
| 01 | [System design prerequisites](01-prerequisites.md) |
| 02 | [Vertical and horizontal scaling](02-scaling.md) |
| 03 | [Load balancing](03-load-balancing.md) |
| 04 | [Consistent hashing and virtual nodes](04-consistent-hashing.md) |
| 05 | [Message queues](05-message-queues.md) |
| 06 | [Publish/subscribe](06-pub-sub.md) |
| 07 | [Event-driven architecture](07-event-driven-architecture.md) |
| 08 | [Caching and cache strategies](08-caching.md) |
| 09 | [Database sharding](09-sharding.md) |
| 10 | [Database indexing and query optimization](10-database-indexing.md) |
| 11 | [Database replication](11-database-replication.md) |
| 12 | [API design basics](12-api-design.md) |

**Roadmap:** API design (rate limiting, versioning, security) → CDN → reliability and failure handling (retries, backoff, circuit breakers, observability) → distributed consistency, CAP, consensus, transactions → estimation and end-to-end design case studies.
