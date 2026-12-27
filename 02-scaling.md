# 02 — Vertical vs. Horizontal Scaling

## 1. What is scaling?

Scaling is increasing a system's ability to handle a growing workload while meeting its performance and reliability targets. Suppose a food delivery backend handles roughly 1,000 requests/s under a tested workload, but a dinner-time surge needs 5,000 requests/s. We need more capacity or a more efficient design.

## 2. Vertical scaling (scale up)

Increase the resources of an existing machine: for example, move from 4 CPU cores and 8 GB RAM to 16 cores and 32 GB RAM.

```mermaid
flowchart LR
    A[One server: 4 cores, 8 GB RAM] --> B[One larger server: 16 cores, 32 GB RAM]
```

A CPU-bound app might benefit from more cores; a memory-bound app might benefit from more RAM. Scaling up is often the simplest starting point, particularly when software is difficult to distribute or the workload fits on one machine.

**Advantages**
- Simple application architecture.
- Minimal coordination overhead across machines.
- May be quick to implement.

**Limitations**
- Hardware has a maximum size.
- Large machines may cost disproportionately more.
- Resizing may involve downtime depending on the platform.
- One machine remains a single point of failure unless redundancy is separately provided.

Adding cores does not guarantee four times the throughput; serial code, I/O, lock contention, and downstream services can limit gains.

## 3. Horizontal scaling (scale out)

Add more instances of the application and distribute incoming work, usually via a load balancer.

```mermaid
flowchart TD
    C[Clients] --> LB[Load balancer]
    LB --> A[Server A]
    LB --> B[Server B]
    LB --> D[Server C]
    A --> DB[(Shared database)]
    B --> DB
    D --> DB
```

If one server can reliably handle 1,000 requests/s, five identical servers might approach 5,000 requests/s under ideal conditions. In practice, plan headroom and test because the load balancer, database, shared cache, network, and coordination can become bottlenecks.

**Advantages**
- Add capacity incrementally.
- Can improve availability when instances and infrastructure are redundant.
- Supports spreading load across machines and potentially across failure domains.

**Limitations**
- More architectural and operational complexity.
- Need to distribute requests and perform health checks.
- Server-local state can cause inconsistent behavior.
- Shared dependencies may become bottlenecks; network failures are possible.

### Why stateless backends help

If a login session only exists in server A's memory, a subsequent request routed to server B may not recognize it. Shared session storage or appropriate token-based authentication lets any healthy backend serve the request. Sticky sessions can sometimes help but reduce flexibility and can cause uneven load.

## 4. Comparison

| Factor | Vertical scaling | Horizontal scaling |
| --- | --- | --- |
| How | Larger machine | More machines |
| Complexity | Usually lower | Usually higher |
| Limits | Maximum machine capacity | Shared bottlenecks and coordination |
| Failure | Larger single machine still can fail | Can survive loss of instances if designed for it |
| Best used | Simpler workload, early stage | Large or variable workload, resilient distributed applications |

Both methods can be combined. Example: use larger database instances for a workload where it is economical, and horizontally scale stateless web servers. The database can later need replicas or sharding based on measured read/write bottlenecks.

## 5. Choose based on evidence

1. Measure latency, throughput, CPU, memory, I/O, errors, and saturation.
2. Locate the actual bottleneck (app, database, external API, or network).
3. Remove waste first, e.g. inefficient queries or unnecessary work.
4. Choose vertical scaling, horizontal scaling, or both.
5. Load test against peak traffic and monitor performance afterward.

## Interview recap

Vertical scaling means improving an existing machine's resources. Horizontal scaling means adding machines and distributing work. Horizontal scaling can offer better flexibility and fault tolerance, but requires load distribution, shared-state management and failure handling.

### Practice

Your app has three healthy backend servers, each tested at 1,000 requests/s. Traffic rises to 2,800 requests/s. Is adding another backend a sensible option? What if the database is already saturated? Explain how you would verify the bottleneck.

Next: load balancing, hashing, and consistent hashing.

