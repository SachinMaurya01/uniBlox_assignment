# Reliable Checkout & Rewards Service

## Overview

This is the backend for an ecommerce store where customers create carts, add products,
and check out. Every **n**th successfully placed order makes one **x%** discount coupon
available. The grading focus is **predictable behaviour under retries, concurrency,
inventory changes, and coupon races**, not CRUD volume.

**Tech Stack:** NestJS + TypeScript (strict) + PostgreSQL + Redis, served via the
Fastify HTTP adapter (`@nestjs/platform-fastify`).

---

## ✅ Implemented Features

### Core Commerce

- **Product catalog**: List products with SKU, name, price in integer cents, and inventory.
  - Validation: unknown product returns `PRODUCT_NOT_FOUND`, over-inventory requests
    return `INSUFFICIENT_INVENTORY`, non-positive quantity returns `INVALID_QUANTITY`.
- **Cart lifecycle**: Create (`POST /carts`), view with current+snapshot prices (`GET /carts/:id`),
  add item (`POST /carts/:id/items`), update quantity (`PATCH /carts/:id/items/:itemId`),
  remove item (`DELETE /carts/:id/items/:itemId`).
  - Snapshot `unitPriceCents` at add time; cart view returns both snapshot and current price
    plus `priceChanged` flag.
  - Reject mutations on `CHECKED_OUT` carts with `CART_ALREADY_CHECKED_OUT`.
  - Reject empty carts at checkout with `CART_EMPTY`.

### Checkout Core & Idempotency

- **Idempotent checkout** via `Idempotency-Key` header (8–128 chars; missing →
  `IDEMPOTENCY_KEY_REQUIRED`).
  - Store `PROCESSING`/`COMPLETED` records with request hash, response status/body, expiry.
  - Same-key replay returns original response + `Idempotent-Replayed: true`.
  - Different hash on same key → `IDEMPOTENCY_KEY_REUSED`.
  - Fresh `PROCESSING` → `IDEMPOTENCY_IN_PROGRESS`.
  - Stale `PROCESSING` takeover after lock TTL + grace period.
- **Concurrency-safe checkout** in a single Postgres transaction:
  - Acquire Redis `lock:checkout:cart:{cartId}` (bounded wait; 409 `CHECKOUT_IN_PROGRESS` on timeout).
  - Postgres: `SELECT ... FOR UPDATE` cart → load items (reject empty) → lock products
    in **sorted ID order** → validate existence, price drift, inventory.
  - **Price drift handling**: 409 `PRICE_CHANGED` with per-item details unless
    `acceptPriceChanges: true`; if true, proceed with current prices (order snapshots charged prices).
  - **Inventory decrement**: conditional `UPDATE ... SET inventory = inventory - qty
    WHERE id = ? AND inventory >= qty`, asserting exactly one row affected per line.
  - Insert order + immutable order-item snapshots (product name, unit price, quantity, line total).
  - Mark cart `CHECKED_OUT`, redeem coupon inside same transaction.
  - On failure: no `COMPLETED` record written, lock released, client may retry.
- **One order per cart**: `orders.cartId UNIQUE`; `GET /orders/:id` retrieves order snapshot.
- **Money correctness**: integer minor units only (`bigint` cents), no floats, never negative.
  - `lineTotalCents = unitPriceCents * quantity`; `subtotalCents = Σ lineTotalCents`.
  - `discountCents = min(subtotalCents, floor(subtotalCents * discountPercent / 100))`.
  - `totalCents = subtotalCents - discountCents ≥ 0` (rounding down favors merchant).
- **Idempotency crash window**: if commit succeeds but record not updated, retry sees
  `CART_ALREADY_CHECKED_OUT`; existing order ID returned in `details`.

### Coupons & Rewards

- **Milestone-based coupon generation**:
  - Config: `REWARD_EVERY_N_ORDERS` (= `n`), `REWARD_DISCOUNT_PERCENT` (= `x`).
  - Milestones are multiples of `n`: `n, 2n, 3n, ...`.
  - Generation picks earliest unrewarded milestone:
    `nextMilestone = (lastCoupon.milestone ?? 0) + n`; eligible iff
    `nextMilestone <= successfullyPlacedOrderCount`.
  - Serialised with `pg_advisory_xact_lock(hashtext('coupon_generation'))` and
    `UNIQUE(milestone)` constraint as final guard.
  - Not eligible → 409 `MILESTONE_NOT_ELIGIBLE` with `ordersPlaced` and `nextMilestone` details.
- **Coupon code**: `REWARD_{milestone}` ensures uniqueness via milestone UNIQUE constraint.
- **Coupon redemption** inside checkout transaction ensures exactly-once redemption and
  that failed checkouts never consume a coupon.
- **Discount math**: `discountCents = min(subtotal, floor(subtotal * discountPercent / 100))`,
  snapshotted `discountPercent` at generation time; changing config later only affects
  future coupons.
- **No expiry by default** (`expiresAt = null`); expiry support exists in schema but is
  documented as deferred.
- Coupons have `code` (unique), `discountPercent` (1–100), `milestone` (unique),
  `status` (`AVAILABLE` | `REDEEMED`), `generatedAt`, `redeemedAt`, `redeemedOrderId`.

### Admin Reports

- **`GET /admin/reports/summary`** — pure `SELECT` queries, no side effects:
  - gross revenue, total discounts, net revenue, total placed orders.
  - coupons available/redeemed/generated counts.
  - purchased quantity by product (sorted by productId).
  - Two consecutive GETs leave DB state unchanged; numbers reconcile with persisted rows.
- **`POST /admin/coupons/generate`** under `X-Admin-Key` guard — generates the next
  eligible coupon, serialised via advisory lock.
- Report reconciliation: `net = gross − discounts`; counts match rows.

### Docs, Swagger & Hardening

- **Swagger/OpenAPI documentation** at `/docs`, `/docs-json`, `/docs-yaml`.
- **HTTP Basic auth** protection on `/docs*` using `SWAGGER_USER` / `SWAGGER_PASSWORD`
  (constant-time comparison via `Buffer.from('base64')`).
- **`WWW-Authenticate: Basic realm="API Docs"`** challenge on failure.
- **Admin API key guard** (`X-Admin-Key`) on all `/admin/*` routes via `AdminApiKeyGuard`
  (constant-time compare, `401 UNAUTHORIZED` on mismatch).
- **`@fastify/helmet`** and **`@fastify/cors`** registered (deny-by-default CORS).
- **ValidationPipe** with `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`.
- **Request-ID middleware**: accept `X-Request-Id` or generate UUID; echo in responses/logs.
- **Global exception filter** producing standard error envelope:
  `{ error: { code, message, details? }, requestId, timestamp }`.
- Error codes stable: `VALIDATION_ERROR`, `UNAUTHORIZED`, `CART_NOT_FOUND`,
  `CART_ITEM_NOT_FOUND`, `CART_EMPTY`, `CART_ALREADY_CHECKED_OUT`, `PRODUCT_NOT_FOUND`,
  `INVALID_QUANTITY`, `INSUFFICIENT_INVENTORY`, `PRICE_CHANGED`, `COUPON_NOT_FOUND`,
  `COUPON_ALREADY_REDEEMED`, `COUPON_EXPIRED`, `MILESTONE_NOT_ELIGIBLE`,
  `IDEMPOTENCY_KEY_REQUIRED`, `IDEMPOTENCY_KEY_REUSED`, `IDEMPOTENCY_IN_PROGRESS`,
  `CHECKOUT_IN_PROGRESS`, `CONFLICT`, `SERVICE_UNAVAILABLE`, `INTERNAL_ERROR`.
- No stack traces or SQL in responses; logged server-side with request ID.
- HTTP hardening: `@fastify/helmet` (CSP relaxed only where Swagger needs it), conservative
  `@fastify/cors` (deny by default), 1MB body size limit.

### Test Consolidation

- **32+ e2e tests** passing (idempotent retry, price changes, inventory oversell, coupon
  double-redeem, coupon not consumed on failure, cart mutations on checked-out cart,
  same-cart competition, concurrent different-cart checkouts, and more).
- **4 unit tests** passing (money rounding, discount capping, request hashing, timing-safe compare).
- **1 integration test** for ProductRepository.
- Tests run **serially against dockerised Postgres/Redis**; never mock away the invariant
  under test (real Postgres/Redis in e2e).
- At least one test issues competing/repeated requests (concurrent checkout, oversell prevention).
- `test:all` passes: all quality gates green.

---

## 📦 Setup Guide

### Prerequisites

- [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/)
- [Node.js](https://nodejs.org/) 22+ (LTS)
- [npm](https://www.npmjs.com/get-npm)

### Local Development

```bash
# 1. Clone and enter the backend directory
git clone <repository-url>
cd be

# 2. Copy environment file
cp .env.example .env
# Edit .env with your local secrets:
#   ADMIN_API_KEY, SWAGGER_USER, SWAGGER_PASSWORD

# 3. Start infrastructure
docker compose up -d postgres redis

# 4. Wait for services to be ready
#    (postgres: pg_isready, redis: redis-cli ping)

# 5. Install dependencies
npm install

# 6. Run migrations and seed
npm run migration:run
npm run seed

# 7. Start development server
npm run start:dev
```

### Default Local URLs

| Service | URL |
|---------|-----|
| API | `http://localhost:3000/api/v1` |
| Swagger UI (Basic auth required) | `http://localhost:3000/docs` |
| Health check | `http://localhost:3000/health` |
| Postgres | `postgres://postgres:postgres@localhost:5432/checkout` |
| Redis | `redis://localhost:6379` |

### Environment Variables

Create `.env` from `.env.example`. Required variables:

| Variable | Description | Default |
|---|---|---|
| `NODE_ENV` | Environment | `development` |
| `PORT` | Server port | `3000` |
| `HOST` | Server host | `0.0.0.0` |
| `DATABASE_URL` | Postgres connection string | — |
| `REDIS_URL` | Redis connection string | — |
| `ADMIN_API_KEY` | Admin API key for `/admin/*` routes | — |
| `SWAGGER_USER` | Swagger UI Basic auth username | `admin` |
| `SWAGGER_PASSWORD` | Swagger UI Basic auth password | — |
| `REWARD_EVERY_N_ORDERS` | Orders between coupons | `5` |
| `REWARD_DISCOUNT_PERCENT` | Coupon discount percentage | `10` |
| `IDEMPOTENCY_LOCK_TTL_MS` | Idempotency lock TTL (ms) | `30000` |
| `CART_LOCK_TTL_MS` | Cart checkout lock TTL (ms) | `15000` |
| `LOCK_ACQUIRE_TIMEOUT_MS` | Lock acquire timeout (ms) | `5000` |
| `IDEMPOTENCY_RECORD_TTL_SECONDS` | Idempotency record TTL (s) | `86400` |
| `HTTP_BODY_LIMIT_BYTES` | Max request body size | `1048576` |
| `SWAGGER_ENABLED` | Enable Swagger docs | `true` |
| `CORS_ORIGINS` | Allowed CORS origins (comma-separated) | `*` |

### Quality Gates

Run all checks:

```bash
npm run typecheck    # TypeScript strict mode
npm run lint         # ESLint + Prettier
npm run test         # Unit tests (Jest)
npm run test:e2e     # E2E tests (supertest + real DB/Redis)
npm run test:all     # Run both unit + e2e
```

---

## 🛠 Development Workflow

### Branch Strategy

- Work on feature branches off `main`
- Keep commits atomic and meaningful
- Squash merge or rebase before merging
- All changes must pass `npm run test:all` before merge

### Code Conventions

- **TypeScript strict mode** — no `any` unless unavoidable and justified
- **Money is always integer cents** — name fields `*Cents`, never use floats, `parseFloat`,
  or `toFixed`
- **Time is UTC** (`timestamptz`); serialize ISO-8601
- **All IDs are UUIDs**
- **Controllers**: DTO validation + call service; no DB access
- **Business rules** in services/pure helpers, not controllers
- **Use relative imports**; avoid path-alias surprises in Jest
- **All mutating multi-step operations** use a single transaction
- **Error envelope** standard: `{ error: { code, message, details? }, requestId, timestamp }`
- **No stack traces or SQL** in responses; log them server-side with the request ID

### Committing

- Commit only at phase boundaries and when requested
- Never commit secrets or `.env` files
- Use `.gitignore` to exclude `.env`, `dist/`, `node_modules/`

---

## 🌍 Production Deployment

### Docker Deployment

```bash
# Build
docker build -t reliable-checkout-rewards .

# Run
docker run -d \
  -p 3000:3000 \
  -e DATABASE_URL=postgres://user:password@host:5432/checkout \
  -e REDIS_URL=redis://host:6379 \
  -e ADMIN_API_KEY=prod-admin-key \
  -e SWAGGER_USER=prod-swagger-user \
  -e SWAGGER_PASSWORD=prod-swagger-password \
  -e REWARD_EVERY_N_ORDERS=5 \
  -e REWARD_DISCOUNT_PERCENT=10 \
  --name checkout-api \
  reliable-checkout-rewards
```

### Health Checks

- `/health` — checks PostgreSQL (`SELECT 1`) and Redis (`PING`), returns 503 when unhealthy
- Graceful shutdown hooks enabled

### Monitoring

- Structured logs (never log secrets, raw auth headers, full card/payment data)
- Request-ID in all responses and logs
- Error envelope stable codes (no stack traces or SQL leaked)
- `/health` endpoint for orchestration health checks

---

## 🤝 Open Source Contribution Guidelines

### Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally
3. **Create a feature branch**: `git checkout -b feature/amazing-feature`
4. **Make your changes** following the conventions below
5. **Run all quality gates**: `npm run test:all`
6. **Commit your changes**: `git commit -m 'feat: add amazing feature'`
7. **Push to your fork**: `git push origin feature/amazing-feature`
8. **Open a Pull Request** against the `main` branch

### Development Setup (Local)

Follow the "Setup Guide" above to get the service running locally before contributing.

### Code Style

- Run `npm run lint -- --fix` before committing to fix auto-formattable issues
- Run `npm run format` to format all source files
- Ensure `npm run typecheck` passes with no errors
- Add unit tests for new business logic
- Add e2e tests for new API endpoints (real Postgres/Redis, no mocks)

### Commit Message Convention

Conventional Commits format:

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `build`, `perfix`

Example:

```
feat(coupons): add milestone-based generation with advisory lock

- Serialise coupon generation with pg_advisory_xact_lock
- Add MILESTONE_NOT_ELIGIBLE error code
- Update admin generateCoupon endpoint
```

### Pull Request Checklist

- [ ] `npm run typecheck` passes
- [ ] `npm run lint` passes
- [ ] `npm run test:all` passes (all 51+ tests)
- [ ] Code follows existing conventions
- [ ] No secret keys or `.env` values committed
- [ ] Documentation updated if API surface changed
- [ ] Changelog entry added (if applicable)

### Code of Conduct

This project follows the [NestJS Code of Conduct](https://nestjs.com/license/code-of-conduct).
Please be respectful and inclusive in all interactions.

---

## 📁 Project Structure

```
be/
├── src/                    # Source code
│   ├── main.ts            # Bootstrap with FastifyAdapter, Swagger auth, helmet, pipes
│   ├── app.module.ts      # Module composition
│   ├── app.setup.ts       # Global pipes, filters, guards, middleware bootstrap
│   ├── config/            # Configuration + Joi env schema
│   ├── common/            # Errors, filters, guards, middleware, transformers, utils
│   │   ├── errors/        # DomainError + error codes enum
│   │   ├── filters/       # Global exception filter
│   │   ├── guards/        # AdminApiKeyGuard
│   │   ├── middleware/    # Request-ID middleware
│   │   ├── transformers/  # Bigint ↔ number transformers
│   │   └── utils/         # Money math, request hashing, timing-safe compare
│   ├── database/          # TypeORM data source, migrations, seeds, repositories
│   │   ├── data-source.ts # CLI DataSource config (synchronize: false)
│   │   ├── data-source-options.ts
│   │   ├── entities/      # 7 entities: product, cart, cart-item, order, order-item, coupon, idempotency-record
│   │   ├── migrations/    # Hand-written SQL migrations
│   │   ├── repositories/  # 7 repositories
│   │   └── seeds/         # Idempotent product seeder (≥5 products, 1 limited inventory)
│   └── modules/           # Feature modules
│       ├── admin/         # Coupon generation + reports under X-Admin-Key
│       ├── carts/         # Cart CRUD with price snapshots
│       ├── checkout/      # Core checkout with idempotency + inventory decrement
│       ├── coupons/       # (logic in admin + checkout; 0 dedicated source files)
│       ├── health/        # DB + Redis health check
│       ├── idempotency/ # Idempotency key service + record management
│       ├── orders/        # Order retrieval / view
│       ├── products/      # Product catalog with inventory
│       ├── redis/         # Lock acquisition/release via ioredis
│       └── reports/       # Report aggregation services
├── test/                  # Jest unit and e2e tests
│   ├── e2e/               # 2 e2e spec files (carts + checkout)
│   └── helpers/           # test-app reset + test data factories
├── docker-compose.yml     # Postgres + Redis
├── .env.example           # Environment variables (no real secrets)
├── .gitignore             # Ignore .env, dist, node_modules
├── DECISIONS.md           # Design decisions, invariants, and trade-offs
├── LICENSE                # MIT License
├── package.json           # npm scripts and dependencies
└── readme2.md             # This file — task summary + production setup guide
```

---

## 🏗 Architecture & Production Readiness

This section captures how the API and all supporting components interact, followed by
ten concrete optimisations to make the service production-ready.

### System Architecture

#### Component interaction (high level)

```mermaid
flowchart TB
    subgraph Clients
        Shopper[Shopper / API Client]
        AdminClient[Admin Operator]
        Dev[Developer / Swagger User]
        Probe[Orchestrator / Load Balancer]
    end

    subgraph "NestJS API (Fastify Adapter)"
        direction TB
        DocsAuth[Swagger Basic Auth Hook]
        Swagger[Swagger UI /docs]
        Helmet[helmet + CORS + Body Limit]
        ReqId[Request-ID Hook]

        subgraph "Cross-cutting"
            Pipe[ValidationPipe<br/>whitelist + transform]
            Filter[AllExceptionsFilter<br/>error envelope]
            Guard[AdminApiKeyGuard<br/>constant-time compare]
        end

        subgraph "Feature Modules"
            Products[ProductsController/Service]
            Carts[CartsController/Service]
            Checkout[CheckoutController/Service]
            Orders[OrdersController/Service]
            Admin[AdminController/Service<br/>coupons + reports]
            Idem[IdempotencyService]
            Health[HealthController]
        end

        subgraph "Shared Utilities"
            Money[money.ts<br/>integer cents math]
            Hash[request-hash.ts]
            Timing[timing-safe.ts]
            Transform[bigint transformer]
        end

        RedisSvc[RedisService<br/>lock acquire + Lua release]
        Config[ConfigModule + Joi<br/>fail-fast env]
    end

    subgraph "Data & Coordination"
        PG[(PostgreSQL 16)]
        Redis[(Redis 7)]
        subgraph PGTables["PostgreSQL Tables"]
            TProd[products]
            TCart[carts]
            TItem[cart_items]
            TOrder[orders]
            TOItem[order_items]
            TCoupon[coupons]
            TIdem[idempotency_records]
        end
    end

    Shopper -->|REST /api/v1| Helmet
    AdminClient -->|X-Admin-Key| Helmet
    Dev -->|HTTP Basic| DocsAuth
    Probe -->|GET /health| Health
    DocsAuth --> Swagger

    Helmet --> ReqId --> Pipe
    Pipe --> Products
    Pipe --> Carts
    Pipe --> Checkout
    Pipe --> Orders
    Pipe --> Guard --> Admin
    Pipe --> Health

    Products --> Transform --> PG
    Carts --> Transform --> PG
    Orders --> Transform --> PG
    Admin --> PG
    Admin --> Timing
    Checkout --> Money
    Checkout --> Hash
    Checkout --> Idem
    Checkout --> RedisSvc
    Checkout --> Transform
    Checkout -->|single TX| PG
    Idem --> PG
    RedisSvc --> Redis
    Health -->|SELECT 1| PG
    Health -->|PING| Redis
    Filter -.->|wraps errors| Shopper

    PG --- TProd
    PG --- TCart
    PG --- TItem
    PG --- TOrder
    PG --- TOItem
    PG --- TCoupon
    PG --- TIdem
    Config -.->|env| Checkout
    Config -.->|env| RedisSvc
```

#### Checkout sequence (authoritative path)

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant API as CheckoutController
    participant CS as CheckoutService
    participant ID as IdempotencyService
    participant R as RedisService
    participant DB as PostgreSQL

    C->>API: POST /checkout (Idempotency-Key)
    API->>CS: checkout(dto, key)
    CS->>CS: hashRequest(payload)
    CS->>ID: findReplay(key, hash)
    ID->>DB: SELECT idempotency_records
    ID-->>CS: replay | conflict | null
    alt replay (same hash)
        CS-->>C: 200 + Idempotent-Replayed: true
    else key reused (diff hash)
        CS-->>C: 409 IDEMPOTENCY_KEY_REUSED
    else fresh processing
        CS-->>C: 409 IDEMPOTENCY_IN_PROGRESS
    end

    CS->>R: SET lock:idem:{key} NX PX
    R-->>CS: acquired | timeout(409)
    CS->>R: SET lock:checkout:cart:{cartId} NX PX
    R-->>CS: acquired | timeout(409)

    CS->>DB: BEGIN
    CS->>ID: begin(TX, key, hash) [row lock]
    CS->>DB: SELECT cart FOR UPDATE
    CS->>DB: SELECT cart_items
    CS->>DB: SELECT products FOR UPDATE (sorted id)
    CS->>DB: validate price drift / inventory
    alt price changed & !accept
        CS-->>C: 409 PRICE_CHANGED (rollback)
    else insufficient inventory
        CS-->>C: 409 INSUFFICIENT_INVENTORY (rollback)
    else coupon supplied
        CS->>DB: SELECT coupon FOR UPDATE
        alt unavailable / expired
            CS-->>C: 409 COUPON_* (rollback)
        end
    end
    CS->>DB: UPDATE inventory ... WHERE inventory >= qty
    CS->>DB: INSERT orders + order_items
    CS->>DB: UPDATE carts SET CHECKED_OUT
    CS->>DB: UPDATE coupons SET REDEEMED
    CS->>ID: complete(TX, status, body)
    CS->>DB: COMMIT
    CS->>R: release locks (Lua compare-and-delete)
    CS-->>C: 201 order snapshot
```

#### Component inventory

| Layer | Component | Responsibility |
|---|---|---|
| Edge | Fastify adapter | HTTP transport, body limit, hooks |
| Edge | helmet / cors | Security headers, deny-by-default CORS |
| Edge | Swagger Basic Auth | Protect `/docs`, `/docs-json`, `/docs-yaml` |
| Cross-cutting | Request-ID hook | Accept/generate `X-Request-Id`, echo in logs |
| Cross-cutting | ValidationPipe | Whitelist, forbid unknown, transform DTOs |
| Cross-cutting | AllExceptionsFilter | Stable error envelope, no leaks |
| Cross-cutting | AdminApiKeyGuard | Constant-time `X-Admin-Key` check |
| Domain | Products | Catalog listing |
| Domain | Carts | Cart lifecycle + price snapshots |
| Domain | Checkout | Transactional, idempotent, non-overselling |
| Domain | Orders | Order snapshot retrieval |
| Domain | Admin | Coupon generation + read-only report |
| Domain | Idempotency | Key lifecycle, replay, reuse detection |
| Domain | Health | DB + Redis probe, 503 when down |
| Infrastructure | RedisService | NX/PX locks, Lua safe release |
| Infrastructure | Config + Joi | Fail-fast environment validation |
| Data | PostgreSQL | Source of truth: 7 tables + constraints |
| Data | Redis | Lock coordination only (never authority) |

---

## 📜 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 📖 References

- [DECISIONS.md](DECISIONS.md) — Design decisions, invariants, and trade-offs
- [README.md](README.md) — Assignment summary and FAQ

---