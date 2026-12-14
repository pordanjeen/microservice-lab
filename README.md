# Microservices LAB - Online Shop (Node.js + Express + MySQL)

Microservices architecture with an API Gateway (`:8080`) and three backend services (`product-service` `:3001`, `cart-service` `:3002`, `order-service` `:3003`), each owning its own MySQL database (`product_db`, `cart_db`, `order_db`).

## Run with Local MySQL (Port 3306)

1. Initialize databases and users:
   ```bash
   mysql -uroot -p < db/init/01-init.sql
   ```

2. Install dependencies and start each service in separate terminals:
   ```bash
   cd product-service && npm install && npm run dev
   cd cart-service && npm install && npm run dev
   cd order-service && npm install && npm run dev
   cd gateway && npm install && npm run dev
   ```

## Run with Docker Compose

```bash
cp .env.example .env
docker compose up -d --build
docker compose ps
```

## Verify (26 Automated Checks)

```bash
node tests/e2e.mjs
```

## Test in Postman

Import `postman_collection.json` into Postman. The gateway runs at `http://localhost:8080`.
Demo accounts:
- User: `alice` / `alice123`, `bob` / `bob123`
- Admin: `admin` / `admin123`
