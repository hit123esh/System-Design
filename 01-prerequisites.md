# 01 — System Design Prerequisites

## 1. Example — ShopEasy customer places an order

ShopEasy is our imaginary e-commerce platform. A customer opens the app, browses products and checks out.

```mermaid
flowchart LR
    U[Customer app] -->|DNS resolves domain| H[HTTPS API]
    H -->|Authenticate + authorize| S[ShopEasy backend]
    S -->|Read / write| D[(Database)]
    D --> S -->|JSON response| U
```

The browser finds the server through DNS, opens a secure connection, sends an API request and receives a response. The backend owns the business logic; the database stores users, products and orders. We can start with one application, then evolve it as traffic grows.

## 2. Technical — interview revision

| Keyword | What to say |
| --- | --- |
| Functional requirements | What the system does: browse, order, pay. |
| Non-functional requirements | Performance, scalability, security, availability, correctness. |
| Client–server | Client requests; server processes and returns a response. |
| DNS / IP / TCP | DNS resolves hostnames; IP routes packets; TCP provides reliable ordered delivery. |
| HTTP / HTTPS | Request-response protocol; HTTPS adds TLS encryption and server authentication. |
| REST | Resource-oriented API: GET read, POST create, PUT replace, PATCH partially update, DELETE remove. |
| Authentication / authorization | Verify identity / check permission. Sessions or tokens represent identity. |
| SQL / NoSQL | Relational tables, joins and transactions vs access-pattern-driven document, key-value or other models. |
| Normalization | Reduce redundant data; denormalize selectively for read performance. |
| ACID | Atomicity, consistency, isolation, durability for transactions. |
| Monolith / microservices | One deployable vs independently deployable services communicating over APIs/events. |
| Latency / throughput | Time per request vs requests processed per second. p95/p99 show slow-tail latency. |
| Availability / reliability | Ability to serve requests vs correctness over time. |

**Interview line:** Start by clarifying requirements, then design APIs, data models, components, scale and failure handling.
