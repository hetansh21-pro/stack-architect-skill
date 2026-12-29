# Stack Decision Matrix

Use this table to pick the **right** technology based on real-world constraints — never hype.

---

## 1. Frontend

| Option | Best For | When to Pick | Avoid When |
|---|---|---|---|
| **Next.js (React)** | Full-stack web, SaaS, E-commerce, SEO | Need SSR/SSG, Google SEO, fast first paint, React ecosystem | Simple static micro-site with no dynamic needs |
| **React (Vite SPA)** | Dashboards, internal tools, AI chat UIs | Behind login, rich interactivity, no public SEO needed | Marketing/product pages needing Google indexing |
| **Vue.js** | Rapid small-team web apps | Team prefers clean templates and gentle learning curve | Org strictly standardized on React |
| **HTML / CSS / JS** | Landing pages, portfolios, static docs | Zero-bloat instant loading, minimal state | Complex multi-screen interactive app state |

## 2. Edge / CDN & Reverse Proxy

| Option | Best For | When to Pick |
|---|---|---|
| **CDN (Cloudflare / CloudFront)** | Public websites & media | Serving static files close to global users + free SSL + DDoS shield |
| **Nginx** | Reverse proxy, TLS, rate limits, load balancing | Sitting in front of 1+ backend APIs to hide internal ports & spread load |

## 3. Backend API

| Option | Best For | When to Pick | Avoid When |
|---|---|---|---|
| **FastAPI (Python)** | AI/ML APIs, RAG, data services, clean async REST | Python ML ecosystem, automatic OpenAPI/Swagger docs | Team only knows JS/Java and needs zero Python |
| **Express.js (Node / TS)** | Full-stack TS startups, I/O-heavy REST & WebSockets | Same language across React frontend and backend, fast MVP | Heavy CPU-bound math/video processing |
| **Spring Boot (Java/Kotlin)** | Enterprise, fintech, banking, large teams | Strict typing, mission-critical stability, rich security modules | Solo dev trying to ship a quick weekend MVP |
| **.NET Core (C#)** | High-perf enterprise & Microsoft/Azure orgs | Existing C#/AD/Azure stack, top-tier benchmark throughput | Small JS-only startup team |
| **Django (Python)** | Rapid CRUD, CMS, admin-heavy platforms | Want ORM, auth, security & auto Admin panel out of the box | Ultra-lightweight async microservices |

## 4. Authentication

| Option | Best For | Tradeoff |
|---|---|---|
| **JWT (Stateless)** | Mobile apps, SPAs, microservices | Hard to revoke instantly → use short TTL (15m) + refresh tokens |
| **OAuth 2.0 / OIDC** | "Sign in with Google/GitHub", enterprise SSO, MFA | More setup (redirects, scopes, PKCE), but industry security standard |
| **Server Sessions (Redis)** | Traditional web apps needing instant logout | Requires shared session store (Redis) when scaling horizontally |

## 5. Database (Source of Truth)

| Option | Best For | When to Pick | Avoid When |
|---|---|---|---|
| **PostgreSQL** | Default for almost every new app | ACID SQL + JSONB + `pgvector` AI search + open-source | Never a bad default unless org mandates another DB |
| **MySQL** | Classic read-heavy web apps, CMS | Simple relational schemas, WordPress, existing MySQL team | Need rich extensions like JSONB indexing or pgvector |
| **Oracle DB** | Global banks, airlines, legacy ERP | Enterprise already licenses Oracle & mandates vendor SLA | Startups or greenfield apps (high licensing cost) |

## 6. Cache

| Option | When to Add | Skip When |
|---|---|---|
| **Redis** | Repeat DB reads hurt latency/CPU, API rate limiting, sessions, real-time counters, distributed locks | Early MVP with <1K users and fast indexed Postgres queries |

## 7. Queue / Event Streaming

| Option | Best For | When to Pick | Skip When |
|---|---|---|---|
| **RabbitMQ** | Task/job queues (emails, PDFs, retries, webhooks) | Need easy ops, smart routing, ack/retry/dead-letter queues | You need multi-day replayable event history |
| **Apache Kafka** | High-volume event streams, audit logs, analytics | Millions of events/sec, multiple consumer groups replaying logs | Simple background email queue (overkill!) |

## 8. Containers & Orchestration

| Option | When to Pick | Skip When |
|---|---|---|
| **Docker** | Almost every backend project — reproducible dev & prod | Pure static HTML/CSS site hosted on CDN |
| **Kubernetes (EKS/GKE/AKS)** | Many microservices, auto-scaling, strict zero-downtime SLAs | Single app / early MVP (use managed PaaS instead) |

## 9. Cloud, CI/CD & Monitoring

| Category | Pick | Best Fit |
|---|---|---|
| **Cloud** | **AWS** | Widest service catalog, startup & global default |
| **Cloud** | **Azure** | Enterprise, .NET Core, Entra ID / Active Directory |
| **Cloud** | **GCP** | Best managed Kubernetes (GKE), BigQuery analytics, AI/ML |
| **CI/CD** | **GitHub Actions** | Repositories hosted on GitHub (zero server ops) |
| **CI/CD** | **GitLab CI** | Unified Git + CI + Registry + DevSecOps |
| **CI/CD** | **Jenkins** | Legacy on-prem/air-gapped enterprises |
| **CI/CD** | **Azure DevOps** | Microsoft enterprise governance & Boards |
| **Monitoring** | **Prometheus + Grafana** | Gold-standard metrics scraping, dashboards & 4 Golden Signals alerts |
