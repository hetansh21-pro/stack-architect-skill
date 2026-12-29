# Production Security & Reliability Checklist

Run this checklist **before** launching any real app to production.

---

## 🔐 Authentication & Access Control
- [ ] **Never store plaintext passwords** — hash with `Argon2id` or `bcrypt` (cost >= 10).
- [ ] **Use `HttpOnly`, `Secure`, `SameSite=Lax` cookies** for browser sessions/tokens (protects against XSS theft).
- [ ] **Short-lived JWT access tokens (15m)** paired with rotated refresh tokens.
- [ ] **Check permissions on the backend** for every route (never trust roles/prices sent from the client).
- [ ] **Validate OAuth `state` & PKCE** on social login / SSO flows.

## 🛡️ API & Network Protection
- [ ] **HTTPS / TLS 1.3 everywhere** (terminate cleanly at CDN / Nginx).
- [ ] **Strict rate limiting** on `/login`, `/signup`, `/otp`, and expensive AI/search routes.
- [ ] **Validate every request body** with typed schemas (`Zod`, `Pydantic`, `Bean Validation`).
- [ ] **Use parameterized SQL queries** (never concatenate user input into SQL strings).
- [ ] **Lock down CORS origins** — never leave `Access-Control-Allow-Origin: *` on authenticated APIs.
- [ ] **Hide internal ports** — PostgreSQL, Redis, RabbitMQ, and raw app ports stay inside a private VPC/Docker network.

## 💸 Data Safety & Transactions
- [ ] **Wrap multi-step balance/order writes in ACID SQL transactions** (`BEGIN ... COMMIT`).
- [ ] **Require `Idempotency-Key` headers** on payment and order creation endpoints so retries never double-charge.
- [ ] **Set TTLs on all Redis cache keys** so stale data never lives forever.
- [ ] **Automate daily encrypted database backups** — and test restoring from a backup at least once.

## 🔑 Secrets & Supply Chain
- [ ] **Zero secrets in Git** — use `.env` locally (gitignored) and cloud Secret Manager in production.
- [ ] **Pin container base image versions** (`node:22-alpine`, not `latest`).
- [ ] **Run container as non-root user** inside Dockerfiles.

## 📊 Observability (4 Golden Signals)
- [ ] **Latency** — track `p50`, `p95`, and `p99` response times.
- [ ] **Traffic** — track requests/second per route.
- [ ] **Errors** — alert if `5xx` error rate exceeds `1–2%` for 5 minutes.
- [ ] **Saturation** — track CPU, RAM, DB connection pool usage, and queue backlog lag.
