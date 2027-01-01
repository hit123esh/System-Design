# 11 — Database Replication

## 1. Example — ShopEasy's order history

ShopEasy writes orders to a primary database and uses replicas (copies of the same records) to serve read traffic. Applications don't write to read replicas directly; the replication process applies primary changes.

```mermaid
flowchart LR
    U[ShopEasy customer] -->|Place order| P[(Primary DB)]
    U -->|Read order history| R[(Read replica)]
    P -->|Transaction log changes| R
    P -->|Transaction log changes| R2[(Read replica 2)]
```

With asynchronous replication, the primary can confirm an order before a replica has applied it. A customer reading immediately afterwards might not see the order.

```mermaid
flowchart TD
    A["1. Customer places order #101"] --> B["2. Primary commits and confirms"]
    B --> C["3. Customer reads replica"]
    C --> D["Order missing: replica is behind"]
    D --> E["4. Replica applies order #101"]
    E --> F["5. Customer reads again: order visible"]
    classDef lag fill:#78350f,stroke:#fbbf24,color:#ffffff
    classDef fresh fill:#14532d,stroke:#4ade80,color:#ffffff
    classDef primary fill:#1e3a8a,stroke:#93c5fd,color:#ffffff
    class B primary
    class D lag
    class F fresh
```

Route the customer's recent writes' subsequent reads to the primary, or wait for a caught-up replica. If a primary fails before a committed change is replicated, that change may be lost when a stale replica is promoted.

## 2. Technical — definitions, types & trade-offs

**Definition:** Database replication maintains copies of data on multiple nodes to improve availability, read capacity and fault tolerance. A replication protocol transports committed changes and applies them to other nodes.

### Replication architectures
| Type | How it works | Trade-off |
| --- | --- | --- |
| Single-leader (primary-replica) | One primary accepts application writes; followers apply changes and may serve reads | Simple write ordering; primary write bottleneck and failover needed. |
| Multi-leader | Multiple leaders accept writes and exchange changes | Regional availability/write locality; concurrent updates require conflict handling. |
| Leaderless | Clients/coordinators send writes and reads to multiple replicas | No single leader; quorum, versions and repair may be required. |

### Acknowledgment timing
| Type | How it works | Trade-off |
| --- | --- | --- |
| Synchronous | Required replica acknowledgment before primary confirms client write | Stronger durability subject to configuration; write latency and unavailable replicas can block progress. |
| Asynchronous | Primary acknowledges its local commit independently of replicas | Faster acknowledgment; lag and possible committed-write loss on failover. |
| Semi-synchronous | Wait for some replica receipt/persistence acknowledgment, depending on database | Middle ground; acknowledgment may not imply change is applied/visible. |

### Technical terminology
| Term | Definition |
| --- | --- |
| Primary / leader | Node responsible for accepting and ordering application writes in a single-leader architecture. |
| Follower / read replica | Copy that applies replicated changes; generally read-only for ordinary application writes. |
| Transaction log / WAL | Write-ahead or change log recording updates so they can be recovered/replayed and transmitted. |
| Replication lag | Delay before a committed write reaches/applies at a replica; causes stale reads. Monitor log positions, time and backlog. |
| Replica ACK | Confirmation that changes were received, durably stored or applied depending on configuration; sync ACK alone may not guarantee immediate read visibility. |
| Strong consistency / eventual consistency | Strong read guarantees require a specified consistency model (e.g. linearizable reads reflect latest completed write); eventual consistency converges if updates stop and delivery succeeds. |
| Read-your-writes | A client can observe its own successful updates; route relevant reads to primary or wait for a proven caught-up replica. Time-based routing only approximates this. |
| Quorum | Required number of replicas acknowledging a read/write. With N replicas and R+W>N, read/write sets overlap; that alone does not guarantee linearizability. |
| Failover / promotion | Detect leader failure and make a sufficiently up-to-date eligible replica the new primary. Redirect traffic and restore replica coverage. |
| Split brain / fencing | Multiple nodes mistakenly act as leader; fencing blocks outdated leaders from writes using epochs/leases or coordination. |
| RPO (recovery point objective) | Maximum acceptable data loss, expressed as time since recoverable state. |
| RTO (recovery time objective) | Target maximum time to restore service after disruption. |
| Backup | Separate recoverable snapshot/log archive for accidental deletion, corruption or disasters. Replication can propagate mistakes; it does not replace backups. |

**Takeaway:** Replication copies data to improve read capacity and availability; replication lag, ACK semantics and failover affect correctness and durability. Sharding distributes different records and single-primary write capacity.
