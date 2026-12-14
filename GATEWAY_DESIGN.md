# API Gateway Design Document (Step 3.1)

**Student:** Suppakorn Duangsawat (6807012660238)  
**Email:** `s6807012660238@email.kmutnb.ac.th`  
**Repository:** https://github.com/pordanjeen/microservice-lab  
**System:** Online Shop Microservices (Node.js + Express + MySQL)  
**Public Entry Point:** `http://localhost:8080` (sole published port; backend services run on internal `backend` network)

---

## 1. Route Table

The gateway uses a declarative route table in `gateway/src/config.js`. Adding a new backend service requires adding one route entry rather than duplicating proxy code.

| Public Path (Client) | Target Service | Internal Path | Access Level | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `GET /api/products/**` | `product-service` (`:3001`) | `/products/**` | `public` | Read-only catalog & search (`?q=&limit=&offset=`) |
| `POST, PUT, DELETE /api/products/**` | `product-service` (`:3001`) | `/products/**` | `admin` | Requires valid JWT with `role === 'admin'` |
| `GET, POST, PATCH, DELETE /api/cart/**` | `cart-service` (`:3002`) | `/cart/**` | `user` | Requires valid JWT (`user` or `admin`) |
| `GET, POST /api/orders/**` | `order-service` (`:3003`) | `/orders/**` | `user` | Requires valid JWT (`user` or `admin`) |
| `/internal/**` | *(No route)* | — | **Blocked** | Never exposed externally; path traversal blocked (`400 BAD_PATH`) |
| `POST /auth/login` | API Gateway itself | — | `public` | Issues signed JWT; stricter rate limit (10 req/min/IP) |
| `GET /auth/me` | API Gateway itself | — | `user` | Returns decoded JWT payload |
| `GET /healthz` | API Gateway itself | — | `public` | Liveness probe (used by Docker `HEALTHCHECK`) |
| `GET /health` | API Gateway (aggregates all) | `/health` on all 3 services | `public` | Aggregated readiness (`200 UP` or `503 DEGRADED`) |

---

## 2. Responsibilities (Gateway vs. Backend Services)

| Layer | Responsibilities | Rationale |
| :--- | :--- | :--- |
| **API Gateway (`:8080`)** | Routing & reverse proxy, JWT issuance (`/auth/login`) and signature/expiry verification, coarse-grained RBAC (`public` / `user` / `admin`), rate limiting (`100 req/min` global, `10 req/min` on login), security headers (`helmet`, `cors`), `X-Request-Id` generation & JSON access logging, aggregated `/health`, path traversal protection. | Centralizes cross-cutting concerns in one place so every backend service stays focused on business logic and does not duplicate JWT/rate-limit code. |
| **Product Service (`:3001`)** | Owns `product_db` (`products`, `stock_reservations`); product CRUD validation; atomic stock deduction (`UPDATE ... WHERE stock >= ?`) and idempotent `/internal/stock/reserve` & `/release`. | Only Product Service may read/write `product_db` (Database-per-Service) and guarantee stock never drops below zero. |
| **Cart Service (`:3002`)** | Owns `cart_db` (`cart_items`); manages per-user cart quantities; enriches cart with live names/prices from Product Service with graceful degradation (`degraded: true`). | Keeps cart data isolated while delegating pricing authority to Product Service. |
| **Order Service (`:3003`)** | Owns `order_db` (`orders`, `order_items`); **fine-grained resource ownership check** (`order.user_id === req.userId`, returning `404` for other users' orders); Saga orchestration, compensation, and `Idempotency-Key` enforcement. | The gateway verifies *who* the caller is (`sub`), but only Order Service knows *which* user owns a specific order ID in `order_db`. |

---

## 3. Header Policy

The proxy (`gateway/src/proxy.js`) strictly avoids forwarding `...req.headers` and applies an explicit allow-list:

- **Forwarded from Client (Allow-list `PASS_THROUGH`):**
  - `content-type`, `accept` — required for JSON request/response negotiation.
  - `idempotency-key` — required by Order Service to prevent duplicate orders on retry.
  - `x-simulate-payment` — lab header to simulate payment failure (`fail`) for Saga testing.
- **Dropped / Never Forwarded from Client:**
  - `x-user-id`, `x-user-role` — dropped from client input so a client cannot spoof another user's identity.
  - `authorization`, `cookie`, `host`, `x-forwarded-*`, and any arbitrary custom headers — prevents token leakage to downstream services, host header injection, and unintended header smuggling.
- **Set / Injected by the Gateway Itself:**
  - `x-request-id` — reused from client if provided or generated via `crypto.randomUUID()`, forwarded downstream and returned to the client for distributed log correlation.
  - `x-user-id` (`req.user.sub`) and `x-user-role` (`req.user.role`) — injected exclusively from the verified JWT payload after `authorize()` succeeds.
- **Response Headers Forwarded Back to Client:**
  - `content-type`, `idempotent-replayed`, and gateway-set `X-Request-Id`.

---

## 4. Error Contract

All gateway and service errors follow a consistent JSON shape: `{"error": "<CODE>", ...}`.

| Condition | HTTP Status | JSON Response Body |
| :--- | :---: | :--- |
| Upstream service unreachable / down | `503 Service Unavailable` | `{"error": "SERVICE_UNAVAILABLE", "service": "<name>"}` |
| Upstream exceeds `upstreamTimeoutMs` (5000 ms) | `504 Gateway Timeout` | `{"error": "GATEWAY_TIMEOUT", "service": "<name>"}` |
| Unknown public route | `404 Not Found` | `{"error": "ROUTE_NOT_FOUND"}` |
| Path traversal attempt (e.g. `/api/products/../internal/...`) | `400 Bad Request` | `{"error": "BAD_PATH"}` |
| Missing, invalid, or expired JWT | `401 Unauthorized` | `{"error": "UNAUTHORIZED", "message": "Missing Bearer token \| Invalid token \| Token expired"}` |
| Authenticated user lacks `admin` role | `403 Forbidden` | `{"error": "FORBIDDEN"}` |
| Rate limit exceeded | `429 Too Many Requests` | `{"error": "TOO_MANY_REQUESTS"}` |
| Aggregated `/health` when any service is down | `503 Service Unavailable` | `{"gateway": "UP", "status": "DEGRADED", "services": {...}}` |
