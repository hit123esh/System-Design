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

## 2. Technical — definitions, types & trade-offs

**Definition:** A load balancer is a network intermediary that selects a healthy backend instance for incoming connections or requests, distributing workload and improving availability.

### Algorithms
| Algorithm | How it chooses | When useful / trade-off |
| --- | --- | --- |
| Round robin | Sends traffic in a rotating sequence | Similar server capacities/request costs; ignores current work. |
| Weighted round robin | Allocates more traffic to higher-weight servers | Unequal capacity; weights need tuning. |
| Least connections | Chooses the backend with the fewest active connections | Long-lived or variable-duration connections; connection count may not track actual CPU use. |
| Weighted least connections | Considers connection count relative to capacity | Heterogeneous servers; more state/measurement. |
| Least response time | Chooses based on observed latency (often alongside active load) | Variable backend performance; noisy measurements can cause instability. |
| Random / power of two choices | Random target, or sample two and choose less loaded | Low overhead and good approximate distribution; no deterministic affinity. |
| Hash-based routing | Hash a stable key such as user ID, IP or product ID | Session/cache locality; skew and remapping on membership changes. |
| Consistent hashing | Place servers and keys on a ring | Reduced remapping when backends change; virtual nodes improve balance. |

### Types and operational terms
| Term | Definition |
| --- | --- |
| Layer 4 (transport) | Routes TCP/UDP connections using addresses/ports, without inspecting HTTP content; low overhead. |
| Layer 7 (application) | Inspects HTTP path, host, headers or cookies; supports routing to different services and content-aware policies. |
| Reverse proxy | Receives client requests on behalf of backend servers; can terminate TLS, route or cache traffic. A load balancer is often a reverse proxy. |
| Forward proxy | Sends requests on behalf of clients, e.g. outbound corporate egress. |
| TLS termination | Decrypt HTTPS at the edge/load balancer; internal traffic should still be encrypted when required. |
| Health check | Periodic or passive signal indicating whether a backend can serve traffic. Readiness differs from process liveness. |
| Connection draining | Stop assigning new work to an instance while allowing in-flight connections/requests time to finish. |
| Failover | Redirect work to healthy capacity after a failure. Retry only when safe; use idempotency for write requests. |
| Sticky session / affinity | Prefer the same backend for repeated traffic from a client/key. Local state may still be lost on failure. |
| Global vs local load balancing | Global routes users between regions; local balances instances inside one region. |

**Takeaway:** Match the algorithm to request cost, capacity and affinity. Health checks, draining, redundancy and monitoring prevent the balancer itself from becoming a single point of failure. Routing does not eliminate duplicate business operations.
