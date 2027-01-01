# 02 — Vertical vs Horizontal Scaling

## 1. Example — ShopEasy's traffic grows

A flash sale overwhelms the original backend.

```mermaid
flowchart TD
    T[Heavy sale traffic] --> V[Scale UP]
    T --> H[Scale OUT]
    V --> BIG[One larger server: more CPU and RAM]
    H --> LB[Load balancer]
    LB --> A[Server A]
    LB --> B[Server B]
    LB --> C[Server C]
```

Upgrading the server is simple, but limited by hardware. Adding more servers shares work. If a login session only lives on A, a request to B cannot find it, so store shared session state externally.

## 2. Technical — definitions, types & trade-offs

**Definition:** Scalability is a system's ability to handle growing workload while maintaining acceptable performance. Vertical scaling adds resources to one machine; horizontal scaling adds machines.

| Strategy | How it works | Benefits | Limitations |
| --- | --- | --- | --- |
| Scale up (vertical) | Increase CPU, RAM, storage or I/O capacity | Simple; fewer distributed components | Hardware ceiling, possible downtime, higher cost, single-machine failure |
| Scale out (horizontal) | Add application/worker instances behind a load balancer | Incremental capacity, redundancy, independent scaling | Network overhead, state coordination, shared bottlenecks |
| Scale down / in | Reduce machine resources / remove instances | Lower cost during quiet periods | Need safe connection draining and capacity margin |

### Key concepts
| Term | Definition |
| --- | --- |
| Stateless server | Any healthy instance can process a request using the request and shared/durable state. Makes replacement and scaling easier. |
| Stateful server | Depends on locally retained session or durable state; migration, affinity and failover require coordination. |
| Shared session store | External service that stores login session state so multiple servers can access it. Must itself be secured and available. |
| Sticky sessions (affinity) | Load balancer routes a client to the same instance using a cookie/hash. Avoids some local-state misses but risks uneven load or lost sessions on failure. |
| Bottleneck / saturation | Resource that limits throughput; saturation is sustained operation near capacity, usually increasing queueing and latency. |
| Elasticity | Automatically adapting capacity up or down to match changing demand; scalability is the ability to handle growth, not necessarily automatic. |
| Autoscaling | Policy changes instance count based on CPU, request rate, queue depth or latency. Cooldowns and headroom help prevent oscillation/slow reactions. |
| Single point of failure (SPOF) | A component whose failure stops the system. More app servers do not resolve a single shared database failure. |
| Redundancy / fault tolerance | Redundant components provide spare capacity; fault tolerance means continuing correct service despite defined failures. |
| Load balancing | Distributes incoming work to healthy instances according to policy. |
| Capacity headroom | Spare compute/storage/throughput reserved for spikes and failover. |
| Diminishing returns | Doubling instances may not double throughput because of coordination, database contention or serial work. |

**Example capacity:** If one server handles 1,000 requests/sec at the target latency, 5,000 requests/sec needs at least five servers under ideal balance; provision more for headroom and failures.

**Takeaway:** Measure the bottleneck first. Scale stateless compute horizontally, keep data outside the instance, and separately scale caches, queues and databases.
