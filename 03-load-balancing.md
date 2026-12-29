# 03 — Load Balancing

## 1. Example — three ShopEasy servers

Instead of every customer contacting Server A, a load balancer distributes incoming traffic across healthy servers.

```mermaid
flowchart TD
    U[ShopEasy customers] --> LB[Load balancer]
    LB --> A[Server A: busy]
    LB --> B[Server B: available]
    LB --> C[Server C: available]
    A & B & C --> D[(Shared data / sessions)]
```

Round robin rotates requests. If A is already processing slow requests, least-connections can favor B or C. Hashing can route the same product to one backend to improve cache locality.

## 2. Technical — interview revision

| Algorithm | Decision | Trade-off |
| --- | --- | --- |
| Round robin | A → B → C → A | Simple; ignores request cost |
| Weighted round robin | Higher-capacity nodes get more requests | Needs useful weights |
| Least connections | Fewest active connections | Good for variable connection duration; not perfect load |
| Least response time | Prefer faster measured response | Measurements can fluctuate |
| Random / power of two choices | Random or best of two candidates | Cheap, approximate |
| Hash-based | Hash stable key (user/product) | Affinity, but hotspots and remapping |

- **L4:** Routing at TCP/UDP transport level (IP/port).
- **L7:** Application-aware HTTP routing (path, host, etc.).
- **Health checks:** Remove unhealthy instances; **draining** lets in-flight work finish before removing one.
- **Failover:** Reroute to healthy capacity; retry carefully (idempotency).
- **Sticky sessions:** Useful for legacy local state but avoid if stateless is possible.
- Monitor traffic distribution, active connections, errors, p99 latency and health; make LB redundant.

**Interview line:** Choose a policy based on workload, health, capacity and affinity; routing does not itself make requests idempotent.
