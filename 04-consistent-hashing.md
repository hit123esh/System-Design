# 04 — Hashing, Consistent Hashing & Virtual Nodes

## 1. Why hash-based routing?

Round robin is useful for distributing independent requests, but sometimes a system benefits when requests for the same key reach the same server.

Example: a distributed cache stores product details. If requests for product 123 consistently reach the same cache server, that server can reuse a cached result instead of repeatedly querying the database.

Hash-based placement is commonly used in distributed caches, sharding, object placement, and routing systems.

## 2. Hash functions

A hash function transforms an input into a value in a fixed output space.

```text
hash("product-123") -> 21478932
```

For placement, useful properties include:
- **Determinism:** The same key and hash function produce the same result.
- **Good distribution:** Different keys should be spread across the output space.
- **Efficiency:** Computing a hash should be inexpensive.
- **Stable definition:** All participants must use the same hash function, key encoding and configuration.

Collisions are possible. A placement algorithm can assign multiple keys to the same server; the storage system still distinguishes the original keys.

A hash function is not necessarily cryptographic. Choose based on the workload and threat model; untrusted inputs may require protection against deliberately skewed hashes.

## 3. Ordinary modulo hashing

Given N servers, index them from 0 to N - 1, and select:

```text
serverIndex = hash(key) % N
```

For simplicity, assume these numeric keys are already hash values and that the server list is ordered A, B, C.

| Key hash | Mod 3 | Server |
| ---: | ---: | --- |
| 10 | 1 | B |
| 11 | 2 | C |
| 12 | 0 | A |
| 13 | 1 | B |
| 14 | 2 | C |
| 15 | 0 | A |

### What happens when a new server joins?

Add D to the end of the list. The formula becomes % 4.

| Key hash | Old server (% 3) | New server (% 4) | Remapped? |
| ---: | --- | --- | --- |
| 10 | B | C | Yes |
| 11 | C | D | Yes |
| 12 | A | A | No |
| 13 | B | B | No |
| 14 | C | C | No |
| 15 | A | D | Yes |

Many keys may move because the modulus changes. With evenly distributed hash values and a fixed server ordering where one is appended, when going from N to N + 1 servers, approximately N/(N+1) of keys change assignments (assuming a sufficiently large hash space). The six-key illustration is not large enough to reflect this expected fraction.

In a cache this causes misses, additional backend requests, and temporary latency spikes. In persistent sharding, moving ownership also requires a carefully coordinated data migration. Changing the server order or removing servers may also cause broad remapping.

## 4. Consistent hashing

Consistent hashing maps both key hashes and server identifiers to a circular hash space. For example, a toy ring contains positions 0 through 99; after 99 it wraps back to 0.

Assign a key to the first server encountered clockwise from its hash position (including a server at the exact key position).

```mermaid
flowchart LR
    A["Server A<br/>0"] --> B["Server B<br/>30"]
    B --> C["Server C<br/>70"]
    C --> A
```

The arrows represent clockwise order and wrap-around, not network connections.

| Position range | Owner |
| --- | --- |
| (70, 99] and [0, 0] | A |
| (0, 30] | B |
| (30, 70] | C |

Equivalently, A owns the circular interval (70, 0]. A key at 95 wraps around to A; at 20 it maps to B; at 45 it maps to C.

### Worked example: adding a server

Place D at position 50.

```mermaid
flowchart LR
    A["A: 0"] --> B["B: 30"]
    B --> D["D: 50"]
    D --> C["C: 70"]
    C --> A
```

Only keys in **(30, 50]** move from C to D. Keys at 20, 55 and 95 retain their assignments. This reduces remapping because the hash space and other server positions do not change.

### Worked example: removing a server

Using the original ring A → B → C, remove B. Its interval (0, 30] is transferred to C, its clockwise successor. A's interval is unchanged. C's original keys remain assigned to C, along with B's former keys.

If D has already joined, D is the successor of B instead, so D inherits (0, 30]. Actual data availability depends on caches, replicas and migration strategy; changing placement alone does not copy or recover data.

### How much data moves?

Under reasonably uniform hashing and balanced placement, adding one equal-capacity server to N servers moves approximately 1/(N+1) of keys to the new server; removing one of N servers remaps about 1/N. Actual movement depends on interval sizes, weights, and key distributions. With a single randomly positioned token per server, individual ring ranges can be very unequal.

## 5. Virtual nodes (vnodes)

One physical server per ring position can produce uneven ownership. Example: A at 0, B at 5 and C at 90. B owns 5% of the space, C owns 85%, and A owns the remaining 10%.

Virtual nodes assign multiple ring positions to the same physical server:

```text
A -> hash("A#0"), hash("A#1"), hash("A#2"), ...
B -> hash("B#0"), hash("B#1"), hash("B#2"), ...
C -> hash("C#0"), hash("C#1"), hash("C#2"), ...
```

A key maps to its clockwise vnode and then to that vnode's physical server.

Illustrative ring positions:
```text
0:A → 12:B → 25:C → 38:A → 49:B → 63:C →
76:A → 88:B → 95:C → wrap to 0:A
```

**Advantages**
- Distributes ownership across many ranges, reducing the impact of a single unusually large interval.
- Enables capacity weighting by assigning more suitably distributed tokens to stronger servers.
- On removal, different ranges of a failed server can move to multiple remaining servers rather than one successor.

**Trade-offs**
- More ring metadata and management.
- More token ranges to track and potentially migrate.
- All routing participants must agree on membership and token mapping.
- Virtual nodes balance ownership statistically; they do not guarantee equal request traffic.

A vnode is a logical position, not necessarily another process or machine.

## 6. What consistent hashing does NOT solve

| Problem | Additional approach |
| --- | --- |
| A popular key receives disproportionate traffic | Replicate that key, use a shared cache, request coalescing, or an application-appropriate sharding strategy |
| A server fails and its data was stored only on that server | Replication, durable storage, backups, and failover |
| Peers disagree on active membership | A reliable membership and metadata distribution mechanism |
| Moving ranges overloads storage or networks | Controlled migration, throttling, monitoring and staged rebalancing |
| Different backend capacities | Weighted virtual nodes or other capacity-aware placement |

When placing replicas on the ring, choose distinct physical servers rather than counting two vnodes on the same machine as independent replicas. Consider failure domains as well.

## 7. Implementation sketch

Maintain sorted ring tokens and a mapping from tokens to physical server IDs.

```python
from bisect import bisect_left

def owner_for(key_hash, sorted_tokens, token_to_server):
    if not sorted_tokens:
        raise ValueError("No available servers")
    idx = bisect_left(sorted_tokens, key_hash)
    token = sorted_tokens[idx % len(sorted_tokens)]
    return token_to_server[token]
```

The token search takes O(log T) time for T sorted tokens; storage is O(T). Real implementations handle token collisions, changes to membership, replicas and migration rules. Use the same deterministic hash algorithm in every process (do not assume a language's built-in hash is stable between runs).

## 8. Ordinary vs. consistent hashing

| Factor | Modulo hashing | Consistent hashing |
| --- | --- | --- |
| Selection | hash(key) % N | Hash ring; clockwise token |
| Membership changes | Many keys remapped | Only affected ownership ranges move |
| Lookup cost | O(1) arithmetic after hashing | O(log T) with sorted tokens |
| Distribution | Good with uniform hash and similar servers | Depends on token placement; vnodes help |
| Implementation | Simple | More metadata, rebalancing and coordination |

Choose consistent hashing when stable placement through membership changes matters. For ordinary stateless request balancing without key locality, round robin or load-aware policies may be simpler.

## Interview recap

> Consistent hashing distributes keys and nodes on a fixed logical ring so membership changes remap only affected ranges. Virtual nodes spread a physical server across multiple ring positions for improved balance and redistribution. Replication and membership coordination are separate concerns.

### Practice questions

1. Why does modulo hashing remap many keys when the cluster size changes?
2. Given ring tokens A=0, B=30, C=70, where do keys 20, 45 and 95 map?
3. Add D=50. Which interval changes owner, and why?
4. Remove B from the original ring. Which node inherits B's keys?
5. Why do virtual nodes help? Why cannot they solve a single extremely hot key?
6. How would you prevent two virtual nodes on one physical server from being mistaken for separate replicas?

Next: synchronous vs. asynchronous communication and message queues.

