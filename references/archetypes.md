# Real-World Architecture Archetypes

Reference blueprints for the 6 most common software scenarios.

---

## 1. Startup MVP / SaaS App (`0 – 10K users`)
- **Goal:** Ship fast with minimal operational overhead.
- **Stack:** Next.js • CDN + Nginx • Express.js (TS) or FastAPI • JWT + OAuth • PostgreSQL • Docker • GitHub Actions.
- **Skip for now:** Kubernetes, Kafka, Oracle, multi-region active-active.
- **Trigger to evolve:** Add Redis when DB read CPU > 60%; add RabbitMQ when slow emails/PDFs block requests.

## 2. High-Traffic E-Commerce (`50K – 1M+ users`)
- **Goal:** Fast catalog browsing + zero lost or double-charged checkouts.
- **Stack:** Next.js + CDN • Nginx Load Balancer • Spring Boot / .NET Core • Redis (catalog cache) • PostgreSQL (ACID orders/inventory) • RabbitMQ (emails, PDFs, shipping) • Prometheus + Grafana.
- **Key pattern:** Cache product reads aggressively, always verify stock/price inside the DB transaction.

## 3. AI / ML & RAG Data API (`Data-intensive`)
- **Goal:** Fast streaming responses, controlled GPU/LLM token costs, grounded answers.
- **Stack:** React (SSE Streaming UI) • Nginx (strict rate limiting) • FastAPI (Python async) • Redis (prompt cache & user quotas) • PostgreSQL (`pgvector`) • RabbitMQ/Kafka (async doc ingestion) • GCP/AWS GPU nodes.
- **Key pattern:** Never run long PDF parsing synchronously inside an HTTP request.

## 4. Enterprise Banking & Fintech (`Mission-critical`)
- **Goal:** Zero data loss, strict compliance, MFA, immutable audit trail.
- **Stack:** React Bank Portal • Nginx (mTLS / WAF) • OAuth 2.0 + OIDC (MFA/SSO) • Spring Boot / .NET Core • Oracle DB / PostgreSQL (ACID serializable) • Apache Kafka (immutable audit ledger) • Kubernetes • Azure / AWS.
- **Key pattern:** Require `Idempotency-Key` headers on every money-moving endpoint.

## 5. Real-Time Analytics & Events (`100K+ events/sec`)
- **Goal:** Ingest massive continuous spikes without locking databases.
- **Stack:** Live Apps (WebSockets/HTTP batch) • Express/FastAPI Ingest • Apache Kafka (partitioned buffer) • Redis (atomic real-time counters) • Docker + K8s (auto-scale workers) • Prometheus + Grafana.
- **Key pattern:** Monitor Kafka consumer lag as the earliest warning signal to scale workers.

## 6. Portfolio, Blog or Marketing Site (`Mostly static reads`)
- **Goal:** 100/100 speed, instant global load, zero maintenance.
- **Stack:** HTML/CSS/JS or Next.js SSG • Global CDN • GitHub Actions (auto-deploy on push).
- **Skip completely:** Redis, Kafka, Oracle, Kubernetes, dedicated backend servers.
