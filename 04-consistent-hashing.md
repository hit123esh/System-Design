# 04 — Consistent Hashing & Virtual Nodes

## 1. Example — ShopEasy product cache

Products are mapped to cache servers using a hash. With ordinary modulo hashing, adding a fourth server changes `hash(product_id) % 3` to `% 4`, remapping about 75% of keys under uniform hashes.

Consistent hashing places keys and servers on a logical ring. Walk clockwise from a key to the first server.

```mermaid
flowchart LR
    A[Server A at 10] --> P[Product key at 25]
    P --> B[Server B at 40]
    B --> C[Server C at 80]
    C --> A
    P -. owns .-> B
```

If B fails, key 25 moves clockwise to C; other unaffected intervals keep their owners. If a fourth node joins, only the interval it takes over needs remapping. The record still has to be fetched or migrated.

## 2. Technical — interview revision

- **Hash function:** Stable deterministic mapping from key to hash space; aim for good distribution.
- **Modulo hashing:** Simple; changing N can move most keys (3 → 4 moves ~75%).
- **Consistent hash ring:** Hash both nodes and keys; choose first node clockwise (wrap around).
- Ideal balanced ring: add one equal node to N → about 1/(N+1) keys move; remove one → roughly its share moves.
- **Virtual nodes (vnodes):** Multiple ring positions per physical node smooth uneven intervals; weighted vnode counts can reflect capacity.
- Vnodes add metadata and migration complexity; a very hot individual key can still overload its owner.
- Routing is not data recovery: use source-of-truth fetches, replication or safe migration.
- Consistent hashing does not prevent duplicate processing: use idempotency keys/deduplication.

**Interview line:** Consistent hashing minimizes redistribution when nodes join/leave; virtual nodes improve balance at the cost of metadata and coordination.
