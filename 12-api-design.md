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
    A["POST /orders<br/>Key: abc123"] --> B{"Key already used for this request?"}
    B -->|No| C["Create order<br/>Save key and result atomically"]
    B -->|Yes| D["Return matching existing result"]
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

## 2. Technical — definitions, types & trade-offs

**Definition:** An Application Programming Interface (API) is a contract defining how software components communicate, including available operations, request format, response format, authentication and errors. API design chooses this contract to be predictable, secure and efficient.

### API styles and communication mechanisms
| Type | How it works | Typical use / trade-off |
| --- | --- | --- |
| REST (Representational State Transfer) | Resource-oriented architectural style; uniform, stateless requests, commonly HTTP with JSON | General web/mobile APIs; familiar semantics and HTTP caching; client may over/under-fetch. |
| GraphQL | Typed schema lets client specify fields via a query; mutations handle changes; subscriptions can stream updates | Complex frontend data needs; fewer/leaner network requests but expensive nested resolution and query complexity require controls. |
| RPC / gRPC | Remote Procedure Call exposes service methods; gRPC commonly uses Protocol Buffers and HTTP/2, supports streaming | Internal services; compact strongly typed contracts; browser/external integration may need adapters. |
| SOAP (Simple Object Access Protocol) | XML-based message protocol with structured envelopes; commonly described via WSDL | Enterprise/legacy integrations; formal contracts, comparatively verbose messages. |
| WebSocket | Persistent full-duplex connection; both parties send messages after handshake | Live updates/chat; long-lived connections require resource management and reconnect handling. |
| SSE (Server-Sent Events) | Persistent HTTP response streaming text events from server to client | One-way live updates/streaming; client sends actions separately. |
| Webhook | Service sends an HTTP callback when an event occurs | Payment completion; validate signatures, retry delivery, deduplicate event IDs. |

### REST and HTTP terminology
| Term | Definition |
| --- | --- |
| Resource / endpoint | Resource is an entity such as an order; endpoint is the URL + supported operation. |
| Path / query parameter | Path identifies resource (/products/123); query specifies options (?limit=20). |
| Header / body | Headers convey metadata, authentication and content type; body contains request/response payload. |
| JSON / Protobuf | JSON is human-readable text serialization; Protocol Buffers is schema-based compact binary serialization. |
| Stateless API | Each request carries required context; server need not rely on previous requests' local state. |
| API contract / schema | Defines valid operations, payload fields, types, status codes, errors and compatibility (e.g. OpenAPI for HTTP APIs). |
| Safe / idempotent methods | Safe methods intend no state changes (GET, HEAD, OPTIONS). Idempotent repeated requests have the same intended effect (GET, PUT, DELETE); POST/PATCH aren't inherently idempotent. |
| Idempotency key | Client-generated key reused for retries of one intended operation; atomically reserve/store the key and result, scope to user and operation, reject mismatched payloads. |
| Over-fetching / under-fetching | Receiving unused data / needing extra requests for missing data. GraphQL can reduce both; REST can also aggregate. |
| N+1 problem | One API call may cause one parent query plus separate DB queries per record; batch, join or use data loaders. |

| HTTP method | Intended operation |
| --- | --- |
| GET | Retrieve representation |
| POST | Submit/create or process data |
| PUT | Replace resource representation |
| PATCH | Apply partial modification |
| DELETE | Remove resource |
| HEAD / OPTIONS | Response metadata without content / communication options |

**Status codes:** 1xx informational; 2xx success (200 OK, 201 created, 202 accepted for processing, 204 no content); 3xx redirect/cache validation (304 not modified); 4xx client errors (400 bad request, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 429 too many requests); 5xx server errors (500 internal error, 502 bad gateway, 503 unavailable, 504 gateway timeout).

### Pagination
| Type | Example / trade-off |
| --- | --- |
| Offset | GET /products?limit=20&offset=40. Supports jumping pages but large offsets may scan/skip many rows; concurrent inserts/deletes can shift positions. |
| Cursor (keyset) | GET /products?limit=20&after=1040. Seek from stable unique order (ID or timestamp + ID) using index. Good for infinite scrolling; not necessarily a real-time or consistent snapshot. |

**Rate limiting (introduction):** Limit number of requests per user/key over time to protect service capacity; excess requests may receive 429 and Retry-After. Distributed enforcement needs a coordinated/shared counter or token allocation, not independent full quotas per server.

**Next:** rate-limiting algorithms, API versioning, authentication, authorization and API gateway design.

**Takeaway:** Design resources and stable contracts, select appropriate API style, handle retries safely and paginate data to control cost.
