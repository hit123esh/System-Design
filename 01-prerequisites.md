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

## 2. Technical — definitions, types & trade-offs

**Definition:** System design is the process of choosing a system's components, interfaces, data models and interactions to satisfy requirements at a given scale.

### Requirements and architecture
| Term | Definition |
| --- | --- |
| Functional requirements | Features the system must provide, e.g. place an order or track delivery. |
| Non-functional requirements (NFRs) | Quality constraints: latency, throughput, availability, security, consistency, cost and scalability. |
| Client-server architecture | Clients initiate requests; servers process them and return responses. |
| Three-tier architecture | Presentation (UI), application/business logic and data storage separated into logical layers. |
| Monolith | A single deployable application; modules can be separate internally. Simple to develop initially; deployment and scaling are coupled. |
| Microservices | Independently deployable services with explicit API/event boundaries. Independent scaling and ownership, but network failures, distributed data and operations become harder. |
| Stateless vs stateful | Stateless instances do not depend on request history stored locally; stateful components retain state across requests. |

### Networking and APIs
| Term | Definition |
| --- | --- |
| DNS | Domain Name System: resolves a hostname to IP address(es), with cached records and TTL. |
| IP / port | IP identifies a network address; a transport port identifies a service endpoint on a host. |
| TCP | Connection-oriented, reliable, ordered byte stream; retransmits lost data. |
| UDP | Connectionless datagrams without built-in reliability/order; useful when low overhead or custom recovery matters. |
| HTTP | Application-layer request/response protocol; URL, method, headers, body and status code. HTTP itself is stateless. |
| HTTPS / TLS | HTTP secured by TLS, providing encryption, integrity and server authentication through certificates. |
| API | An explicit interface defining permitted inputs, outputs, errors and behavior between software components. |
| REST | Architectural style using resources, a uniform interface and stateless requests; commonly implemented over HTTP. |
| Authentication / authorization | Authentication verifies identity; authorization determines what that identity may access. |
| Cookie / session / token | Cookies transport browser state or identifiers; a session stores interaction state, often server-side; a token represents claims or permissions. |

### Data and system quality
| Term | Definition |
| --- | --- |
| SQL / NoSQL | SQL relational databases use tables, relations and constraints; NoSQL encompasses key-value, document, wide-column and graph models. Choose by access and consistency needs. |
| Primary key / foreign key | Primary key uniquely identifies a row; foreign key references another table's key to enforce relationships. |
| Normalization / denormalization | Normalize to reduce redundant facts and update anomalies; denormalize selectively to reduce read joins at the cost of duplicated state. |
| ACID | Atomicity: all-or-nothing transaction; consistency: valid invariants; isolation: concurrent transactions behave according to isolation level; durability: committed data survives specified failures. |
| Latency / throughput | Time per operation vs number of operations completed per unit time. |
| p50 / p95 / p99 | Percentiles: e.g. p99=300 ms means about 99% of measured requests finish in 300 ms or less. Tail latency matters at scale. |
| Availability / reliability | Availability is proportion of time/requests service is usable; reliability is probability of correct operation over a period. |
| SLI / SLO / SLA | SLI is a measured metric; SLO is a target (e.g. 99.9% availability); SLA is a formal agreement, sometimes with consequences. |

**Takeaway:** Clarify features, traffic and quality targets; define APIs and data first, then introduce scaling and failure-tolerance where needed.
