# `Development--API-Design-Guidelines.md`

> **Document Purpose:** Establishes company-wide architectural standards, URL design patterns, HTTP semantics, error contracts, and governance rules for all internal microservices, BFFs (Backend-for-Frontend), and external integration APIs across Next.js, Nuxt, and Odoo 18 Enterprise services.

---

## 1. Architectural Styles & Protocols

Selecting the appropriate communication protocol depends on the consumer type, latency bounds, and network topology.

| Protocol / Style           | Primary Application                                              | Data Format               | Transport          | Statefulness |
| -------------------------- | ---------------------------------------------------------------- | ------------------------- | ------------------ | ------------ |
| **REST (JSON over HTTPS)** | Public web/mobile APIs, Next.js / Nuxt BFF layers, Webhooks      | JSON                      | HTTP/1.1 or HTTP/2 | Stateless    |
| **JSON-RPC / XML-RPC**     | Deep Odoo 18 Enterprise model & ORM integrations                 | JSON / XML                | HTTP/2             | Stateless    |
| **gRPC**                   | High-throughput, low-latency service-to-service microservices    | Protocol Buffers (Binary) | HTTP/2             | Stateless    |
| **WebSockets**             | Real-time bidirectional feeds (live notifications, order status) | JSON / Binary             | WS / WSS           | Stateful     |

---

## 2. Resource Naming & URL Structure (REST)

API endpoints represent **resources**, not procedural actions. All REST interfaces must adhere to a strict, predictable structural taxonomy.

### Key Rules

- **Use Nouns, Never Verbs:** Rely on resource nouns instead of action endpoints.
- ❌ `POST /api/v1/getProducts` or `POST /api/v1/createUser`
- ✅ `GET /api/v1/products` or `POST /api/v1/users`

- **Plural Nouns for Collections:** Use plural forms for all resource collections (`/orders`, `/customers`, `/invoices`).
- **Hierarchical Nesting Limit (Max 2 Levels):** Map child resources strictly when they cannot exist independently from the parent. Do not exceed two levels of path nesting to prevent unwieldy URLs.
- ✅ `/api/v1/customers/{customerId}/orders`
- ❌ `/api/v1/customers/{customerId}/orders/{orderId}/items/{itemId}` _(Flatten to `/api/v1/orders/{orderId}/items`)_

- **Query Parameters for Options:** Use URL query parameters exclusively for filtering, searching, sorting, and pagination:
- `GET /api/v1/orders?status=PAID&sort=-created_at&page=2&limit=20`

---

## 3. HTTP Methods & Semantics

APIs must honor standard HTTP method idempotency and safety guarantees.

| Method     | Action                                           | Safe? | Idempotent? | Expected Success Status      |
| ---------- | ------------------------------------------------ | ----- | ----------- | ---------------------------- |
| **GET**    | Retrieve a resource or collection                | Yes   | Yes         | `200 OK`                     |
| **POST**   | Create a new resource or execute a complex query | No    | No          | `201 Created`                |
| **PUT**    | Replace an existing resource completely          | No    | Yes         | `200 OK` or `204 No Content` |
| **PATCH**  | Apply partial, surgical updates to a resource    | No    | No          | `200 OK`                     |
| **DELETE** | Permanently remove a resource                    | No    | Yes         | `200 OK` or `204 No Content` |

> **Idempotency Guarantee:** An idempotent request produces the exact same server state whether executed 1 time or 100 times sequentially. `PUT` and `DELETE` handlers must strictly guarantee idempotency.

---

## 4. Data Control, Schema Validation & Optimization

### Pagination Mechanics

All endpoints returning resource collections **must** enforce pagination to protect system resources.

1. **Cursor-Based Pagination (Default for High-Velocity Data):** Preferred for infinite scroll feeds and rapid updates (e.g., Next.js/Nuxt data tables).

```http
GET /api/v1/orders?limit=20&starting_after=ord_8f9a2b

```

2. **Offset-Based Pagination:** Permitted for static administrative lists.

```http
GET /api/v1/products?page=3&limit=50

```

### Standardized Payload Envelopes

To allow safe metadata expansion without breaking payload contracts, format all JSON responses using standard top-level keys:

```json
{
  "data": [
    {
      "id": "ord_1024",
      "status": "SHIPPED",
      "total_amount": 149.99
    }
  ],
  "meta": {
    "pagination": {
      "limit": 20,
      "has_more": true,
      "next_cursor": "ord_1025"
    }
  }
}
```

### Schema Validation

All inbound payloads must be validated at the boundary (e.g., using **Zod** in TypeScript or Pydantic in Python) before passing data to service handlers. For automated testing guidelines covering schema assertions, refer to the [Testing Strategy](Development--Testing-Strategy).

---

## 5. Standardized Error Handling (RFC 7807)

API error responses must use standard HTTP status codes combined with machine-readable payloads formatted per the **RFC 7807 Problem Details** standard.

### HTTP Status Code Taxonomy

- `200 OK` / `201 Created`: Request succeeded.
- `400 Bad Request`: Client validation error or malformed JSON syntax.
- `401 Unauthorized`: Missing or expired authentication token.
- `403 Forbidden`: Authenticated identity lacks permission for the resource.
- `404 Not Found`: Target resource or endpoint does not exist.
- `422 Unprocessable Entity`: Business logic rule violation.
- `429 Too Many Requests`: Rate limit exceeded.
- `500 Internal Server Error`: Unhandled server exception.

### RFC 7807 Standard Response Schema

```json
{
  "type": "https://api.company.com/errors/invalid-payload",
  "title": "Invalid Request Payload",
  "status": 400,
  "detail": "The request body failed schema validation.",
  "instance": "/api/v1/orders",
  "code": "ERR_VALIDATION_FAILED",
  "invalid_params": [
    {
      "name": "quantity",
      "reason": "Field 'quantity' must be an integer greater than 0."
    }
  ],
  "timestamp": "2026-07-24T13:00:49Z"
}
```

> **Operational Note:** Detailed internal stack traces must **never** be exposed in public error responses. For details on how 500-level errors are logged and monitored internally, review the [Observability, Logs & Metrics](Operations--Observability-Logs-And-Metrics) standard.

---

## 6. Security, Versioning & API Governance

### API-First Specification Workflow

Every new API or contract modification must follow an **API-First** lifecycle using OpenAPI 3.1 specifications before implementation begins.

1. **Draft OpenAPI 3.1 Contract:** Design Phase.
   Author or update the machine-readable OpenAPI 3.1 YAML specification file within the repository's `/docs/openapi` directory.

2. **Conduct Contract Code Review:** Review Phase.
   Submit a Pull Request containing only the OpenAPI spec changes. Obtain approval from frontend, backend, and integration leads.

3. **Generate Client & Server Stubs:** Generation Phase.
   Run automated generators to produce TypeScript types (for Next.js/Nuxt) and backend interface stubs automatically from the spec.

4. **Build and Validate Handlers:** Implementation Phase.
   Implement business logic while continuous integration pipelines validate runtime responses against the OpenAPI contract.

### Versioning & Sunset Policy

- **URL Path Versioning:** Include major version numbers in the URL path (`/api/v1/orders`, `/api/v2/orders`).
- **Deprecation Notice:** Deprecated endpoints must return the standard `Sunset` HTTP header specifying the end-of-life timestamp:

```http
Sunset: Wed, 11 Nov 2026 00:00:00 GMT
Deprecation: @1731283200

```

---

## 7. Cross-Module Enterprise Governance Links

To avoid duplication across engineering standards, specific operational topics are governed by their respective wiki modules:

- **Authentication, OAuth 2.0, JWTs & RBAC:** Governed by the [Access Control & IAM Matrix](Security--Access-Control-And-IAM-Matrix).
- **API Keys, Secrets & Vault Injection:** Governed by the [Secret Management Guidelines](Security--Secret-Management-Guidelines).
- **Security Scanning & OWASP Compliance:** Governed by the [Information Security Policy](Security--Information-Security-Policy).
- **API Gateway Rate Limiting & NGINX Infrastructure:** Governed by [DevOps & Infrastructure](DevOps--DevOps-And-Infrastructure).

---
