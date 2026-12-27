# 01 — System Design Prerequisites

## 1. What is system design?

System design defines the architecture, components, interfaces and data flow of a system to satisfy its requirements. A good design balances speed, reliability, scalability, security and cost.

- **Functional requirements:** What the system must do (e.g. place an order, show order status).
- **Non-functional requirements:** How well it must work (e.g. respond within 200 ms at a specified percentile, tolerate machine failures).

High-level design (HLD) describes components and interactions; low-level design (LLD) describes implementation details such as classes, functions and interfaces.

## 2. Client-server architecture

The client initiates a request, the server executes business logic and returns a response. A database persists data. For example, a client sends a request to create an order; the backend validates it, writes it to the database and responds with the order ID.

```mermaid
flowchart LR
    C[Client: web or mobile app] -->|HTTP request| S[Backend server]
    S -->|Query or update| D[(Database)]
    D -->|Result| S
    S -->|HTTP response| C
```

The backend is responsible for validating inputs and enforcing authorization; never rely on the client alone. A client can retry requests, but retries of operations with side effects need care.

**Stateless server:** Does not need local session state from a prior request to process the next request. Session information can be stored in a shared store or represented by validated tokens. Stateless application servers are usually easier to scale horizontally.

## 3. TCP/IP and DNS

When entering a domain name, the browser generally needs to find the server's IP address. DNS maps names to records such as IPv4 (A) or IPv6 (AAAA) addresses. A resolver may use cached records or contact authoritative DNS servers indirectly.

- **IP:** Addressing and routing packets between machines; delivery is not guaranteed by IP itself.
- **TCP:** Reliable, ordered byte stream with retransmissions, congestion control and connection management. Connection establishment usually involves a three-way handshake.
- **UDP:** Datagram transport without TCP's delivery and ordering guarantees. HTTP/3 runs over QUIC, which uses UDP but implements its own reliable transport features.

A simplified HTTPS request over TCP:

1. Resolve the domain with DNS (if not cached).
2. Establish a TCP connection (or reuse one).
3. Negotiate TLS and verify server identity.
4. Send HTTP request; server processes it.
5. Receive and interpret response.

Connections, caches and protocol versions can change this sequence.

## 4. HTTP and HTTPS

HTTP defines a request-response format and semantics. A request contains a method, target, headers and sometimes a body. A response contains a status code, headers and optionally a body.

HTTPS is HTTP protected by TLS: data in transit is encrypted, integrity-protected and the server can be authenticated using its certificate. HTTPS does not by itself guarantee that application inputs are safe or that data is encrypted at rest.

| Method | Common purpose | Safe? | Idempotent by HTTP semantics? |
| --- | --- | --- | --- |
| GET | Read a resource | Yes | Yes |
| POST | Create a resource or submit an action | No | No |
| PUT | Replace a resource at a known URI | No | Yes |
| PATCH | Apply partial changes | No | Not necessarily |
| DELETE | Remove a resource | No | Yes |

Idempotent means repeating the same request has the same intended effect, not necessarily the same response. For example, deleting an existing resource twice may return different status codes.

| Status | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | Success with no response body |
| 400 | Bad request |
| 401 | Valid authentication credentials are missing or invalid |
| 403 | Server refuses the request |
| 404 | Resource not found |
| 409 | Conflict |
| 429 | Too many requests |
| 500 | Internal server error |
| 503 | Service unavailable |

## 5. REST API design

REST is an architectural style based on resources, stateless communication and a uniform interface. HTTP APIs often use resource-oriented paths, methods and status codes, even if they do not follow every REST constraint.

Example:
- GET /orders/123 — retrieve an order.
- POST /orders — request creation of an order.
- PATCH /orders/123 — update fields such as delivery instructions if permitted.
- GET /orders?status=pending&limit=20 — filter and paginate.

Good API design includes input validation, consistent error formats, appropriate authorization, pagination, predictable naming, versioning when breaking changes are necessary, and idempotency keys for retried operations such as payment initiation.

## 6. Authentication and authorization

**Authentication:** Establishes identity. Example: signing in with a password or external identity provider.

**Authorization:** Determines whether the authenticated identity has permission to perform an action. Example: only the owner of an order can cancel it.

A session cookie can refer to server-side session data. A signed JWT can carry claims that the server verifies; signing protects integrity but does not normally encrypt the payload. Enforce expiration, issuer and audience checks as applicable, and use HTTPS.

## 7. Databases and data modeling

SQL databases commonly represent data in related tables, supporting relational joins, constraints and transactions. NoSQL describes multiple database families such as document, key-value, wide-column and graph databases.

| SQL / relational | NoSQL families |
| --- | --- |
| Tables, rows, relationships | Model varies by family |
| Often strong relational constraints and SQL querying | Often designed around particular access patterns |
| Example: orders and users linked by foreign keys | Example: key-value cache or JSON documents |

Choose based on query patterns, relationships, consistency needs, workload, and operational costs. SQL databases can scale horizontally and NoSQL databases can support transactions; neither label guarantees a particular scaling or consistency model.

### Indexes

A database index is a data structure that speeds up finding rows or records. A B-tree index is useful for many equality and range queries. Without a suitable index, a database may need to scan many records.

Example: an index on orders.user_id can accelerate searches for a user's orders. An index costs storage and must be maintained when data is inserted, updated or deleted. Index selection should reflect actual queries.

### Normalization

Normalization separates data to reduce redundancy and update anomalies. E.g. store the user profile once in a users table and refer to its ID from orders rather than duplicating the whole user profile in every order.

Denormalization deliberately duplicates or precomputes data to speed up particular reads, with added storage and consistency work.

### Transactions and ACID

- **Atomicity:** Transaction operations succeed together or are rolled back.
- **Consistency:** A valid database state remains valid under declared constraints and correct transaction logic.
- **Isolation:** Concurrent transactions are governed by an isolation level controlling which interleavings and anomalies are allowed.
- **Durability:** Committed writes survive failures within the database's documented durability guarantees.

Example: transfer money between two accounts by debiting and crediting in one transaction. Ensure balance constraints and concurrency are handled correctly.

## 8. Monoliths and microservices

```mermaid
flowchart LR
    U[Client] --> M[Monolith: orders, payments, users]
    M --> DB[(Database)]
```

A monolith bundles application functionality into one deployable unit. It may have well-structured internal modules and multiple instances. Microservices split capabilities into independently deployable services, typically with clear interfaces and ownership.

| Monolith | Microservices |
| --- | --- |
| Simpler local calls and deployments at small scale | Independent deployments and selective scaling |
| Easier debugging and transactions within a single app | Requires network communication, monitoring, failure handling and data coordination |
| Changes may require redeploying the whole app | More operational overhead and potential distributed failure modes |

Start with a modular monolith when it meets requirements. Split services for a concrete need such as independent release cadence, isolation or significantly different scaling demands.

## 9. Metrics: performance and reliability

- **Latency:** Time for one operation (e.g. 50 ms). Report percentiles such as p95 or p99 to capture slow requests.
- **Throughput:** Number of completed operations per unit time (e.g. 1,000 requests/s).
- **Concurrency:** Number of operations in progress at the same time.
- **Availability:** Fraction of time or eligible requests for which service is available, based on the chosen measurement.
- **Reliability:** Ability to perform correctly under specified conditions over time.
- **Scalability:** Ability to handle a larger workload by adding resources without an unacceptable degradation of service.

Example: if three independent queries take 2, 3 and 5 s, serial execution ideally consumes 10 s, whereas concurrent execution ideally consumes 5 s plus overhead. Parallelism can improve latency but can overload shared resources; bound concurrency and measure.

## Interview self-check

1. What happens after you type a URL in a browser?
2. How do HTTP and HTTPS differ?
3. What is the distinction between authentication and authorization?
4. Why does indexing make some writes more expensive?
5. Explain latency versus throughput.
6. When is a modular monolith preferable to microservices?

Next: vertical vs. horizontal scaling.

