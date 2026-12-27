# 03 — Load Balancing

## 1. What problem does load balancing solve?

When an application runs on one backend, each incoming request must go to that backend. Horizontal scaling introduces additional application instances, but clients need a way to find and select healthy instances.

A **load balancer** accepts traffic and distributes it among a pool of eligible backends according to a policy.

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

Benefits include distributing work, supporting horizontal scaling, routing around failed instances and giving clients a stable endpoint. A load balancer is not guaranteed to fix a slow database or shared dependency; measure the real bottleneck.

## 2. How it works

1. A client sends a request to the service's public endpoint.
2. The load balancer accepts the connection or request.
3. It selects a healthy backend using its configured algorithm and eligibility rules.
4. It forwards the traffic. A proxy-style load balancer may manage a separate upstream connection and return the backend response to the client.
5. Health checks and metrics update backend eligibility and inform operational decisions.

A Layer 4 load balancer may balance connections rather than individual HTTP requests. A Layer 7 load balancer can make application-level routing decisions.

## 3. Load balancing algorithms

| Algorithm | How it selects a backend | When it helps | Limitations |
| --- | --- | --- | --- |
| Round Robin | Rotate through the eligible backends | Similar capacity and short, similar work | Uneven request duration can overload a server |
| Weighted Round Robin | Give higher-weight backends more selections | Different server capacities | Static weights may miss changing load |
| Least Connections | Choose backend with fewest active connections | Connections have variable lifetimes | Connection count may not reflect CPU load or multiplexed requests |
| Least Outstanding Requests | Choose backend with fewer in-progress requests | HTTP requests with varied processing times | Requires tracking outstanding work |
| Hash-based routing | Map a key to a backend using a hash | Locality or stable key assignment | Unequal keys, hotspots, and remapping when pool changes |
| Random / power of two choices | Pick a random backend, or compare two sampled backends | Low-overhead selection | Random alone can be uneven; sampling depends on its metric |

### Round Robin worked example

Three equally weighted healthy servers A, B and C receive six requests:

```text
Request:  1  2  3  4  5  6
Server:   A  B  C  A  B  C
```

Every server receives two requests. Equal request counts do not mean equal processing load: A might receive two slow database queries while B and C receive quick cache hits.

### Weighted Round Robin worked example

A has twice the tested capacity of B and C. Configure approximate weights A:B:C = 2:1:1. Over many eligible requests, A gets around half and B and C get around a quarter each. Actual distribution and sequence depend on implementation and health.

### Least Connections worked example

| Server | Active connections |
| --- | ---: |
| A | 12 |
| B | 4 |
| C | 7 |

The next connection is routed to B, assuming equal weights and all servers healthy. If many HTTP requests share one connection, counting outstanding requests may be a better signal than counting connections.

### Hash-based routing worked example

One simple policy chooses an index from:

```text
server_index = hash(key) mod number_of_servers
```

The same key is sent to the same server while the pool membership and mapping remain unchanged. Keys might be user IDs or record IDs. However, when servers are added or removed, the modulus changes and many existing keys can move. This leads to cache misses or state migration; consistent hashing addresses the remapping problem. We will examine it separately.

## 4. Layer 4 vs Layer 7

| Layer 4 (transport) | Layer 7 (application) |
| --- | --- |
| Routes using IP addresses, ports, protocol and connection state | Can route using HTTP host, path, headers or other application-level information |
| Can operate without interpreting HTTP contents | Can implement path-based or host-based routing |
| Often used for TCP or UDP services | Often used for HTTP APIs and websites |
| Does not require terminating HTTP/TLS to inspect application content | Typically needs access to decrypted HTTP data for content-based routing |

Example: route /orders requests to an order service and /products to a product service. This is application-aware routing, not merely choosing replicas of the same service.

## 5. Health checks, failover and draining

- **Health checks:** Test whether a backend is available and ready to receive traffic. Examples include TCP checks or an HTTP readiness endpoint.
- **Failure thresholds:** Repeated failures can remove a backend from rotation; repeated successes can restore it. Avoid flapping due to a single brief failure.
- **Connection draining:** Stop assigning new work to a backend during deployment while allowing existing connections or requests to finish up to a timeout.
- **Timeouts:** Slow backends should not hold resources indefinitely. Retries must be bounded and safe for the operation; retrying an order creation without idempotency can create duplicates.
- **Load balancer redundancy:** The load balancer itself can become a single point of failure. A redundant design uses multiple healthy load-balancing instances or a service with equivalent failover guarantees.

Health checks do not guarantee every request succeeds. A backend may fail after a successful check or during a request.

## 6. Session management and sticky sessions

A server-local login session can break after horizontal scaling:

```text
Login request -> A (stores session in local memory)
Next request  -> B (cannot find session)
```

Options:
1. **Shared session store:** All backends can retrieve the same session by ID. Adds a shared dependency that needs availability and capacity planning.
2. **Validated tokens:** Each backend can verify a signed token using appropriate keys, expiry and claims; token revocation and rotation still require design.
3. **Sticky sessions:** Route subsequent requests from a user to the same backend, often using a cookie. This may be necessary for stateful workloads, but uneven demand and backend failure can harm load distribution and session continuity.

Where possible, make application instances stateless so losing an instance does not lose the only copy of important state.

## 7. Metrics to monitor

- Per-backend request rate, active connections, outstanding requests.
- Response latency (p50, p95, p99), errors, dropped/timeout requests.
- CPU, memory, connection pools, database saturation.
- Healthy backend count, retries and failover behavior.

Example: five instances each tested at 1,000 requests/s do not necessarily deliver 5,000 requests/s in production. Shared database limits, network overhead and traffic imbalance may reduce capacity.

## Interview recap

A load balancer distributes work across healthy backend instances. Choose its algorithm according to server capacity, request duration and whether stable key placement is important. Keep application state accessible across instances, provide health checks and redundancy, and measure the bottleneck before scaling.

### Practice questions

1. Why is round robin insufficient if requests have very different processing durations?
2. When might least outstanding requests work better than least connections?
3. What is the difference between weighted round robin and least connections?
4. What happens if a backend fails while processing a request?
5. How does local session storage affect horizontal scaling?
6. Why can a load balancer not solve database saturation by itself?

Next: hashing-based routing, consistent hashing and virtual nodes.

