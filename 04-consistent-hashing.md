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

With virtual nodes, A, B and C each appear several times around the ring, rather than just once. Their smaller intervals are spread across the hash space, so random unequal gaps are less likely to leave one server with most of the keys.

## 2. Technical — definitions, types & trade-offs

**Definition:** Consistent hashing is a distributed placement algorithm designed to minimize the number of keys that change owners when nodes join or leave. It is commonly used for distributed caches and storage partitions.

### How it works
1. Hash node identifiers and keys into a fixed circular hash space.
2. Locate the key; traverse clockwise to the first node (wrap around at the end).
3. When a node is added, it takes responsibility for the preceding interval; when removed, its interval moves to its successor. Actual data must still be migrated, replicated or fetched.

| Term | Definition |
| --- | --- |
| Hash function | Deterministic mapping from a key to an integer; distributed placement needs approximately uniform distribution. |
| Hash space / ring | Logical circle of possible hash values, not a physical network topology. |
| Modulo hashing | Assign key to hash(key) mod N. With uniform hashes, changing from N=3 to 4 remaps about 75% of keys. |
| Consistent hash ring | A sorted set of node positions; each position owns keys in the interval after its predecessor up to itself. |
| Wrap-around | After the highest hash value, continue at the lowest; ensures every key has an owner. |
| Remapping / rebalancing | Updating key ownership when cluster membership changes. With equal, balanced nodes, addition moves roughly 1/(N+1) of keys; removal moves roughly the departing node's share. |
| Virtual node (vnode) | Multiple ring positions for each physical node. Smaller intervals distribute ownership more evenly and help account for heterogeneous capacity. |
| Weighted placement | More virtual nodes/weight for larger servers; balance by load rather than just key count. |
| Hot key / skew | A single popular key or uneven request frequency can overload a node even with uniform hashing and many vnodes. |
| Replication factor (RF) | Number of copies desired; placement can select successive distinct physical nodes for replicas. Consistent hashing alone does not replicate data. |
| Membership / routing metadata | Mapping of live nodes and token positions; clients/routers need a sufficiently current and consistent view. |
| Rendezvous hashing (HRW) | Score each key-node pair and select highest score. Minimizes movement without a ring; naive lookup scores all nodes. |

**Trade-offs:** Fewer cache misses and migrations under churn, but extra routing metadata, vnode tuning and failure handling. For hot keys consider read replicas or replicated hot entries; virtual nodes cannot split one single key by themselves.

**Takeaway:** Use consistent hashing to minimize ownership changes, vnodes to improve balance, and explicit migration/replication to preserve data. Duplicate requests still require idempotency.
