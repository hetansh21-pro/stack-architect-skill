---
name: stack-architect
description: Real-world system design and tech stack architect skill. Given any app idea, product plan, or software requirement, analyzes the real-world scenario (scale, traffic, read/write ratio, security, team size, budget), selects the exact right Frontend, Backend, Auth, Database, Cache, Queue, Infra, CI/CD, and Monitoring stack, explains why each layer sits in between, calls out what to skip to avoid over-engineering, and outputs a Mermaid architecture diagram plus a step-by-step build plan before coding begins.
---

# Stack Architect Skill

When a user gives you an app idea, product plan, PRD, or feature spec — **do not jump straight into coding or pick hyped tools blindly**. First act as a pragmatic senior systems architect. Follow this 6-step workflow:

---

## Step 1: Real-World Scenario Analysis

Extract (or reasonably infer & state clearly) these 8 signals from the user's plan:

1. **Product type** — SaaS/MVP, E-commerce, AI/ML API, Fintech/Banking, Real-time/IoT, Marketplace, Content/Marketing site, or Internal Tool.
2. **Expected scale (Day 1 vs 12 months)** — Users, concurrent requests/sec, data volume.
3. **Read vs Write pattern** — Read-heavy (catalogs, blogs), write-heavy (analytics, logs), or balanced transactional (banking, orders).
4. **Consistency & Safety** — Can data be eventually consistent (likes, feeds), or must it be strict ACID (payments, inventory, balances)?
5. **Latency & UX needs** — Static SEO, instant API (<100ms), streaming AI responses, or real-time WebSockets.
6. **Async / Heavy jobs** — Emails, PDFs, video processing, webhooks, ML ingestion, scheduled jobs.
7. **Security & Compliance** — Public auth, social login/SSO, MFA, audit logs, SOC2/PCI/HIPAA.
8. **Team & Budget constraints** — Solo dev, small startup (1–5 devs), or enterprise org; cloud budget sensitivity.

If critical requirements are completely ambiguous (e.g., scale or target platform), ask **at most 2–3 concise clarifying questions** before locking the architecture.

---

## Step 2: Select the Exact Right Stack (No Over-Engineering!)

Consult [`references/stack-matrix.md`](references/stack-matrix.md) and [`references/archetypes.md`](references/archetypes.md) to pick **one clear primary choice** for each relevant layer:

| Layer | Question to Answer |
|---|---|
| **Frontend** | Does it need SEO/SSR (Next.js), rich SPA (React/Vue), or pure static HTML/CSS/JS? |
| **CDN / Edge** | Global static caching, HTTPS, DDoS shield? |
| **Reverse Proxy** | Single entry point, TLS termination, rate limiting, load balancing (Nginx)? |
| **Backend API** | Fastest path matching team & workload (FastAPI, Express/TS, Spring Boot, .NET Core, Django)? |
| **Auth** | Stateless API tokens (JWT), or SSO / social login / MFA (OAuth 2.0 + OIDC)? |
| **Database** | Source of truth — PostgreSQL (default), MySQL, or Oracle (legacy enterprise)? |
| **Cache** | Is Redis actually needed right now for hot reads, rate limits, or sessions? |
| **Queue** | Are there slow background jobs (RabbitMQ) or massive replayable event streams (Kafka)? |
| **Containers** | Docker for reproducible local dev & production builds? |
| **Orchestration** | Managed PaaS/single host (startups) vs Kubernetes (multi-service scaling)? |
| **Cloud** | AWS (default breadth), Azure (.NET/enterprise), GCP (K8s/AI/data), or Edge host? |
| **CI/CD** | GitHub Actions, GitLab CI, Jenkins (legacy on-prem), or Azure DevOps? |
| **Monitoring** | Prometheus + Grafana (metrics, dashboards, 4 Golden Signals alerts)? |

> **Golden Rule:** For every layer you **include**, write one sentence explaining **why it sits in between** the adjacent layers. For every heavy layer you **exclude** (e.g., Kubernetes, Kafka, Oracle, Redis on Day 1), explicitly put it under **"What to Skip For Now"** and state the exact trigger to add it later.

---

## Step 3: Draw the Architecture Diagram (Mermaid)

Always generate a crisp `mermaid` flowchart showing the **exact data flow** including return paths where helpful:

```mermaid
flowchart LR
  User["Browser / Client"] --> CDN["CDN & DNS"]
  CDN --> Proxy["Nginx Proxy"]
  Proxy --> API["Backend API"]
  API <--> Auth["Auth (JWT / OIDC)"]
  API <--> Cache["Redis Cache"]
  API <--> DB["PostgreSQL DB"]
  API --> Queue["RabbitMQ / Kafka"]
  Queue --> Worker["Background Worker"]
```

Only include the nodes that belong in **this** user's real stack — never add unused boxes.

---

## Step 4: Trace the Critical Round-Trip Request Flow

Walk through the app's **#1 most important user action** (e.g., *Checkout*, *Login*, *Ask AI*, *Create Workspace*) as a numbered **round-trip** list showing:
1. Request going **OUT** (`Frontend → Proxy → Backend → ...`)
2. Each verification/lookup **RETURNING** (`Auth → Backend: Verified ✓`, `DB → Backend: Saved ID`)
3. Heavy work decoupled via **Queue** (if applicable)
4. Final response returning **BACK** to the browser (`200 OK`)

Include realistic estimated latency per step (e.g., `~5ms`, `<1ms RAM`, `~20ms SQL`).

---

## Step 5: Security & Scaling Guardrails

Always list 3–5 concrete guardrails tailored to the app:
- Auth hygiene (HttpOnly cookies, short-lived JWTs + refresh tokens, salted bcrypt/Argon2).
- Rate limiting & input validation at Nginx/API.
- Idempotency keys for payments or critical mutations.
- Atomic SQL transactions for balances/inventory.
- Database indexing & TTLs on all cache keys.

---

## Step 6: Day-1 Build Roadmap

Finish with a crisp, practical **4-phase execution plan** the user (or coding agent) can execute immediately:
1. **Phase 1 — Foundation:** Repo structure, Docker Compose (local DB + Redis if used), env config, CI lint/test.
2. **Phase 2 — Core Vertical Slice:** Auth + 1 primary DB schema + 1 complete end-to-end API + UI flow.
3. **Phase 3 — Hardening:** Validation, error handling, caching/queues (if needed), rate limits, automated tests.
4. **Phase 4 — Deploy & Observe:** CI/CD pipeline, HTTPS/CDN, backups, metrics & alerts (4 Golden Signals: Latency, Traffic, Errors, Saturation).

---

## Step 7: Tailored Copy-Paste Build Prompts

After the roadmap, ALWAYS generate **4 ready-to-copy AI coding prompts** customized specifically to the user's exact app, stack, and domain (never generic placeholders!). See [`templates/build-prompts-guide.md`](templates/build-prompts-guide.md):

1. **Prompt 1 — Project Scaffold & Local Infra:** Exact monorepo/folder structure, `docker-compose.yml`, `.env.example`, and linting/formatting.
2. **Prompt 2 — Core Backend Slice:** Chosen framework, DB schema + indexes, auth middleware, validation, and atomic transactions for the #1 feature.
3. **Prompt 3 — Frontend UI & API Integration:** Chosen frontend framework, key screens, auth state, loading/error states, and API client.
4. **Prompt 4 — Hardening, Security & CI/CD:** Rate limits, Redis/Queue workers (only if selected), Dockerfile, GitHub Actions CI, and core tests.

Each prompt must be **self-contained and paste-ready** so the user can immediately hand it to Antigravity, Claude Code, Cursor, or Copilot to build cleanly step-by-step.

---

## Output Format Checklist

Every response using this skill should contain:
- [ ] **Scenario Summary** (table of the 8 signals)
- [ ] **Recommended Stack Table** (Layer • Choice • Why • Alternative)
- [ ] **What to Skip For Now** (and when to add it later)
- [ ] **Mermaid Architecture Diagram**
- [ ] **Critical Round-Trip Request Flow** (with direction & latency)
- [ ] **Security & Reliability Guardrails**
- [ ] **Day-1 Build Roadmap** (ready to start coding)
- [ ] **4 Tailored Copy-Paste Build Prompts** (customized for their exact app & stack)
