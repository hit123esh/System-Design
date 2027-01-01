# 12 — API Design Basics

## 1. Example — ShopEasy

An API defines how the frontend requests data or actions from the backend.

```mermaid
flowchart LR
    U["Customer"] --> F["ShopEasy app"]
    F -->|"HTTP request"| A["Backend API"]
    A --> D[("Database")]
    classDef client fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef service fill:#dcfce7,stroke:#15803d,color:#14532d
    class U,F client
    class A,D service
```

### REST endpoints

| Customer action | Method | Endpoint |
| --- | --- | --- |
| Browse products | GET | `/products` |
| View product | GET | `/products/123` |
| Place order | POST | `/orders` |
| Update address | PATCH | `/users/42/address` |
| Remove cart item | DELETE | `/cart/items/123` |

Use resource names in URLs, not verbs: `GET /products/123` instead of `GET /getProduct/123`.

### Prevent duplicate orders

A customer places an order. The server creates it, but the response is lost. Retrying with the **same idempotency key** prevents a second order.

```mermaid
flowchart TD
    A["POST /orders<br/>Key: abc123"] --> B{"Key already used?"}
    B -->|No| C["Create order<br/>Save key and result atomically"]
    B -->|Yes| D["Return existing result"]
    C --> E["Customer receives order"]
    D --> E
    classDef decision fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef action fill:#fef3c7,stroke:#d97706,color:#78350f
    class B decision
    class C action
    class D,E success
```

### Pagination: don't return millions of products

Products sorted newest first, page size = 3:

| | Page 1 | Page 2 after new product 106 arrives |
| --- | --- | --- |
| Offset | 105, 104, 103 | **103**, 102, 101 (duplicate!) |
| Cursor | 105, 104, 103 | 102, 101, 100 |

Offset skips positions, which can shift when rows are inserted. Cursor continues after the last seen item.

## 2. Technical — quick revision

### API styles and communication mechanisms

| Type | Key idea | ShopEasy use |
| --- | --- | --- |
| REST | Resource-based HTTP endpoints | Product/order APIs |
| GraphQL | Client selects fields, including related data | Product detail screen |
| gRPC | Typed RPC, typically Protobuf over HTTP/2 | Internal microservices |
| SOAP | XML-based messaging protocol | Legacy integrations |
| WebSocket | Persistent bidirectional connection | Live order tracking |
| Webhook | Event-triggered HTTP callback | Payment confirmation |

**GraphQL:** reduces over-fetching and under-fetching; one client request may still trigger multiple backend calls. REST can also aggregate data. Limit GraphQL query complexity and avoid N+1 queries.

### REST and HTTP

- GET reads; POST commonly creates; PUT replaces; PATCH partially updates; DELETE removes.
- Status codes: **200** OK, **201** created, **400** bad request, **401** unauthenticated, **403** forbidden, **404** not found, **429** rate limited, **500** server error.
- Idempotency means repeating the same operation has the same intended effect. GET, PUT and DELETE are idempotent by HTTP semantics; POST is not inherently idempotent.
- For retried order/payment POSTs, use an `Idempotency-Key`, scope it to the authenticated user and operation, enforce an atomic unique constraint, and reject mismatched request payloads with the same key.

### Pagination trade-offs

- **Offset:** `GET /products?limit=20&offset=40` — simple and allows jumping to page numbers; large offsets may be slow and changing data can cause duplicates or skipped rows.
- **Cursor:** `GET /products?limit=20&after=1040` — seek from a stable, unique sort key (e.g., ID or timestamp + ID) using an appropriate index. Good for infinite scrolling; not a guarantee of a real-time or snapshot-consistent list.

**Rate limiting (intro):** cap API requests per user/key; return HTTP 429 when exceeded. A shared counter is needed when enforcing a global limit across multiple instances. Next: rate-limiting algorithms, API versioning, authentication and authorization.

> Takeaway: Design resource-oriented, predictable APIs; choose the right communication mechanism, protect retries against duplicate side effects, and paginate large responses.
