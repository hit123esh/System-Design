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

## 2. Technical — interview revision

| | Vertical scaling | Horizontal scaling |
| --- | --- | --- |
| Method | Bigger machine | More machines |
| Pros | Simple; few architecture changes | More capacity, failure isolation |
| Cons | Hardware limit, downtime/cost, SPOF | Coordination, networking, load balancing |
| State | Can remain local | Prefer stateless compute; state in durable/shared storage |

- **Stateless server:** Any healthy instance can serve a request; do not rely on local session state.
- **Sticky sessions:** Preserve routing affinity, but complicate balancing and failover.
- **Scale based on evidence:** CPU, memory, latency, throughput, queue depth, DB saturation.
- Horizontal scaling is not automatically linear: a shared database can remain the bottleneck.

**Interview line:** Scale out stateless app servers behind a load balancer; independently scale data storage and dependencies.
