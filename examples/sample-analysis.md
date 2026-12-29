# Worked Example — Food Delivery App (`50K Users`)

**User prompt:** *"I want to build a food delivery web app for one city, targeting ~50K users and 500 local restaurants."*

---

## 1. Scenario Summary

| Signal | Analysis |
|---|---|
| Product Type | E-Commerce / On-demand Marketplace |
| Expected Scale | ~50K users, peak ~400 req/s at dinner rush (7–10 PM) |
| Read vs Write | Read-heavy menus (90%), transactional orders (10%) |
| Consistency | Strict ACID for payments & order status; eventual for menus |
| Latency & UX | Fast SEO menu browsing (<100ms), live order status updates |
| Async Jobs | SMS/email receipts, restaurant notifications, rider assignment |
| Security | Customer login, restaurant RBAC, payment webhooks |
| Team & Budget | Small team (2–4 devs), cost-sensitive cloud spend |

---

## 2. Recommended Stack

| Layer | Choice | Why |
|---|---|---|
| **Frontend** | Next.js (React + TS) | Fast SEO restaurant pages + dynamic live checkout |
| **CDN / Edge** | Cloudflare | Caches food photos & JS bundles close to city users |
| **Proxy** | Nginx | SSL termination, rate limiting & load balancing during dinner spikes |
| **Backend** | Express.js (TypeScript) | Same language as frontend; great async I/O for order APIs |
| **Auth** | JWT + OAuth 2.0 | Quick phone/Google login + role claims (`customer`, `restaurant`, `rider`) |
| **Database** | PostgreSQL | ACID transactions for payments & orders + JSONB for flexible menus |
| **Cache** | Redis | Caches restaurant menus (<1ms) + tracks live order status |
| **Queue** | RabbitMQ | Async restaurant alerts, SMS/email receipts & retry safety |
| **Containers** | Docker | Consistent dev/staging/prod environment |
| **Cloud** | AWS (managed RDS + containers) | Reliable backups and easy scaling later |
| **CI/CD** | GitHub Actions | Automated tests + deploy on every push to `main` |
| **Monitoring** | Prometheus + Grafana | Alert if checkout 5xx errors spike during dinner rush |

### What to Skip For Now
- **Kubernetes** — Too complex for 2–4 devs; use managed containers first. Adopt K8s once you have 6+ microservices.
- **Apache Kafka** — RabbitMQ is much simpler for order notifications & receipts. Move to Kafka if building fleet-wide live analytics streams.
- **Oracle DB** — Expensive licensing; PostgreSQL covers everything cleanly.

---

## 3. Architecture Diagram

```mermaid
flowchart LR
  User["Customer / Restaurant (Next.js)"] --> CDN["Cloudflare CDN"]
  CDN --> Proxy["Nginx Proxy"]
  Proxy --> API["Express.js API"]
  API <--> Auth["JWT / OAuth"]
  API <--> Cache["Redis Cache"]
  API <--> DB["PostgreSQL DB"]
  API --> Queue["RabbitMQ"]
  Queue --> Worker["SMS / Email / Rider Worker"]
  API --> Mon["Prometheus + Grafana"]
```

---

## 4. Critical Round-Trip Flow (`POST /api/orders`)

1. `Frontend → Proxy` (**Blue**, ~8ms): Customer clicks **Place Order** with cart & `Idempotency-Key`.
2. `Proxy → API` (**Blue**, ~2ms): Nginx checks rate limits and forwards request.
3. `API → Auth` (**Blue**, ~1ms): Verifies JWT signature & customer role.
4. `Auth → API` (**Green**, ~1ms): Returns `Valid ✓ (user_id: 42)`.
5. `API → Redis` (**Blue**, ~1ms): Checks latest menu item prices & promo code.
6. `Redis → API` (**Green**, ~1ms): Returns cached menu prices (`HIT`).
7. `API → PostgreSQL` (**Blue**, ~20ms): Atomic SQL transaction creates order & marks payment pending.
8. `PostgreSQL → API` (**Green**, ~4ms): Returns committed `ORD-5102`.
9. `API → RabbitMQ` (**Amber**, ~3ms): Publishes `order.placed` for restaurant alert + email receipt.
10. `API → Proxy → Frontend` (**Green**, ~7ms): Returns `201 Created` (`Order Placed ✓`) in **~48ms total**.

---

## 5. Day-1 Build Roadmap

1. **Phase 1 — Foundation:** Monorepo (`web/` + `api/`), `docker-compose.yml` (Postgres + Redis + RabbitMQ), GitHub Actions lint/test.
2. **Phase 2 — Vertical Slice:** Auth + restaurant/menu schema + end-to-end checkout flow with `Idempotency-Key`.
3. **Phase 3 — Hardening:** Redis menu caching (60s TTL), RabbitMQ worker for receipts/notifications, rate limiting.
4. **Phase 4 — Launch & Observe:** Deploy behind Cloudflare + Nginx HTTPS, daily DB backups, Grafana checkout latency & error alerts.
