# Microservices Lab Report (Node.js + MySQL)

**Student:** Suppakorn Duangsawat (6807012660238)  
**Email:** `s6807012660238@email.kmutnb.ac.th`  
**Repository:** https://github.com/pordanjeen/microservice-lab  
**Date:** December 14, 2026

## 1. Automated End-to-End Verification (`node tests/e2e.mjs`)

- **Command:** `node tests/e2e.mjs` (against `http://localhost:8080`)
- **Result:** **`26 passed, 0 failed`**
  - Level 3 (Gateway routing, `X-Request-Id`, `/internal` blocked): 5/5 passed
  - Level 4 (Auth, roles, validation, `X-User-Id` anti-spoofing): 7/7 passed
  - Level 2 (Cart CRUD, stock check, Product enrichment): 4/4 passed
  - Level 5 (Saga payment fail + compensation, order confirm, stock deduction, cart clear, `Idempotency-Key` replay, order ownership isolation, concurrent OOS `409`, order cancel + stock release): 10/10 passed

*(Attach your screenshot of `node tests/e2e.mjs` showing `Result: 26 passed, 0 failed` here when submitting.)*

---

## 2. Answers to "Question for your report" (Levels 1–5)

### Level 1 (Page 10) — Connection Pool vs. `createConnection()`
**Question:** *Why use a connection pool instead of one `createConnection()`? What happens when several services share one MySQL instance and each sets a large `connectionLimit`?*

- **Why a connection pool (`mysql.createPool`) instead of a single `createConnection()`:**
  1. **Concurrency:** A single connection handles one query at a time, serializing concurrent HTTP requests and creating a bottleneck under load. A pool maintains multiple reusable connections so concurrent requests execute in parallel.
  2. **Lower overhead:** Reusing open connections avoids paying the TCP handshake and MySQL authentication cost on every request.
  3. **Auto-recovery:** If a connection drops due to idle timeout or a brief network glitch, a single `createConnection()` stays dead until manually recreated, whereas a pool automatically replaces broken connections.
- **What happens when multiple services share one MySQL instance with large `connectionLimit` values:**
  - MySQL has a global `max_connections` limit (default `151`). If several services (or multiple scaled replicas of each service) each set a large `connectionLimit` (e.g., 50 per instance × 4 instances = 200), the sum exceeds `max_connections`.
  - New queries fail with `ER_CON_COUNT_ERROR` ("Too many connections"), memory usage on the MySQL server spikes (each connection allocates per-thread buffers), and one noisy service can starve the other services from getting DB connections.

---

### Level 2 (Page 20) — Client-Supplied `X-User-Id`
**Question:** *In this level any client can send `X-User-Id` and act as anyone. Explain why that is dangerous and how Level 4 fixes it.*

- **Why it is dangerous:**
  - `X-User-Id` is just a plain HTTP header controlled by the caller. Without authentication, any attacker can send `X-User-Id: u1` (or enumerate `u1`, `u2`, `u99`) to view other users' carts/orders, place orders on their behalf, or cancel their orders (Broken Access Control / Identity Spoofing).
- **How Level 4 fixes it:**
  1. **Signed JWT verification at the Gateway:** Clients must authenticate via `POST /auth/login` to obtain an HMAC-signed JWT containing `{ sub, username, role }`. Protected routes run `authorize()` which verifies the signature and expiration with `jwt.verify(token, config.jwtSecret)`.
  2. **Header allow-list & overwrite (`gateway/src/proxy.js`):** `x-user-id` is removed from `PASS_THROUGH`, so any `X-User-Id` sent by the client is dropped. The gateway injects `headers['x-user-id'] = req.user.sub` and `headers['x-user-role'] = req.user.role` strictly from the verified JWT.
  3. **Network isolation (Level 5):** Only the API Gateway publishes port `8080`; backend services sit on the internal Docker `backend` network with no published ports, preventing external clients from bypassing the gateway.

---

### Level 3 (Page 25) — Forwarding All Headers (`...req.headers`)
**Question:** *If the proxy forwarded all headers (`...req.headers`) instead of an allow-list, what security problems could appear? Give two examples.*

1. **Identity / Privilege Spoofing (`X-User-Id`, `X-User-Role`):**
   - If a client sends `X-User-Id: u2` or `X-User-Role: admin` on a public or misconfigured route (or before the gateway overwrites them), forwarding `...req.headers` passes the attacker's forged trust headers directly to backend services, letting them impersonate another user or escalate privileges.
2. **Host Header / Hop-by-Hop & Credential Leakage (`Host`, `Authorization`, `Cookie`, `Connection`):**
   - Forwarding the client's `Host` header to an internal upstream can cause host-header mismatches, broken virtual routing, or cache poisoning.
   - Forwarding `Cookie` or raw `Authorization` headers to every downstream microservice leaks sensitive session tokens to services that do not need them (increasing blast radius if one service logs headers or is compromised), and forwarding hop-by-hop headers like `Transfer-Encoding` / `Connection` can trigger HTTP request smuggling.

---

### Level 4 (Page 29) — Defending Against Forged `X-User-Id` Inside the Internal Network
**Question:** *Someone who gets inside the internal network can send a forged `X-User-Id` straight to Cart Service. Propose two ways to prevent this.*

1. **Zero-Trust JWT Verification in Each Service (Defense in Depth):**
   - Instead of trusting a plain `X-User-Id` header, the gateway forwards the signed JWT (or a short-lived internal JWT signed with an asymmetric key pair RS256/ES256), and every backend service verifies the signature using the public key. An attacker inside the network cannot forge a valid token without the private signing key.
2. **Mutual TLS (mTLS) + Shared Internal Auth Token (`X-Internal-Token`):**
   - **mTLS** (e.g., via a service mesh or TLS client certificates): Backend services only accept connections from peers presenting a valid client certificate signed by the internal CA (restricting direct calls to the API Gateway or authorized services).
   - **Shared Internal Secret (`X-Internal-Token`):** As a lighter-weight layer, services require a secret header injected only by the gateway/authorized services and reject requests missing or mismatching it (note: mTLS is stronger because it also encrypts traffic and prevents sniffing the token on the wire).

---

### Level 5 (Page 37) — Safe Compensation Release vs. Unsafe Blind Retry of `POST /orders`
**Question:** *Why is it safe for Order Service to call `release` "just in case" when the `reserve` call timed out, but not safe to simply retry `POST /orders` without an `Idempotency-Key`?*

- **Why calling `/internal/stock/release` "just in case" is safe:**
  - The `/internal/stock/release` endpoint is **idempotent** by `orderRef` using the `stock_reservations` table with `SELECT ... FOR UPDATE`:
    - If `reserve` actually timed out *before* committing, no row exists in `stock_reservations` -> `release` returns `404 RESERVATION_NOT_FOUND` and touches **0** stock.
    - If `reserve` actually succeeded before the timeout, `release` restores the exact reserved quantities and marks the row `RELEASED`.
    - If `release` is called a second time, it sees `status === 'RELEASED'` and returns `200` (`replayed: true`) without adding stock twice.
- **Why blindly retrying `POST /orders` without an `Idempotency-Key` is NOT safe:**
  - `POST /orders` creates a new order row (`AUTO_INCREMENT` ID), deducts stock, and charges payment. Without an `Idempotency-Key`, if the first request succeeded on the server but the response was lost over the network, retrying creates a **duplicate order**, deducts stock **twice**, and charges the customer **twice**.
  - With `Idempotency-Key` + `UNIQUE KEY uq_user_idem (user_id, idempotency_key)`, the database guarantees at most one order per `(user_id, idempotency_key)` and returns the original order (`200` + `Idempotent-Replayed: true`) on replay.

---

## 3. Step 5.6 Experiments ("Break it on purpose")

| # | Experiment | Verified / Expected Behavior | Status Code & Key Body / Observation |
| :---: | :--- | :--- | :--- |
| **1** | Stop `product-service`, then call `GET /health`, `GET /api/cart`, `POST /api/orders` | Gateway stays up and reports degraded health; Cart degrades gracefully; Order refuses to place order without live pricing | - `GET /health` → `503` `{"gateway":"UP","status":"DEGRADED","services":{"product":{"status":"DOWN",...},"cart":{"status":"UP",...},"order":{"status":"UP",...}}}`<br>- `GET /api/cart` → `200` with `"degraded": true` (items shown with `"available": null`)<br>- `POST /api/orders` → `503` `{"error":"PRICING_UNAVAILABLE"}` |
| **2** | Call `GET /api/cart` 3 more times, then check `cart-service` `/health` | After 3 consecutive failures (`failureThreshold = 3`), `productClient` circuit breaker opens and fails fast in milliseconds | `GET http://localhost:3002/health` → `{"service":"cart-service","status":"UP","db":"UP","productCircuit":"OPEN"}` |
| **3** | Start `product-service`, wait 10 seconds (`resetTimeoutMs = 10000`), call `GET /api/cart` again | Circuit transitions `OPEN → HALF_OPEN`, trial request succeeds, circuit returns to `CLOSED` | `GET /api/cart` → `200` (`"degraded": false`), `cart-service /health` → `"productCircuit": "CLOSED"` |
| **4** | Add item to cart and call `POST /api/orders` with `X-Simulate-Payment: fail` *(Verified in E2E & Postman)* | Order fails at Step 4 and Saga compensation calls `/internal/stock/release` to restore stock | `POST /api/orders` → `402` `{"status":"FAILED","failure_reason":"PAYMENT_DECLINED","error":"PAYMENT_DECLINED"}`; `GET /api/products/:id` confirms stock restored to original value |
| **5** | Send `POST /api/orders` twice with the same `Idempotency-Key` *(Verified in E2E & Postman)* | Second request returns the exact same order without creating a duplicate or deducting stock again | 1st call → `201 Created` (`status: "CONFIRMED"`, e.g. `id: 2`); 2nd call → `200 OK` with header `Idempotent-Replayed: true` and identical `id` |

*(Note: Experiments 4 and 5 were executed and verified directly via `node tests/e2e.mjs` and Postman. To record live screenshots for Experiments 1–3 on your machine, start `MySQL80`, run all 4 services or `docker compose up -d`, stop `product-service`, and run the 3 checks above.)*
