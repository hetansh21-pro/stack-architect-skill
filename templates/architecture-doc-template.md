# Architecture Decision Record (ADR) — `[Project Name]`

- **Status:** Draft | Accepted | Superseded
- **Scale Target:** Day 1: `____ users` • 12 Months: `____ users`
- **Owner / Team Size:** `____`

---

## 1. Real-World Scenario
- **Product Type:**
- **Read vs Write Pattern:**
- **Consistency Need:** Strict ACID / Eventual
- **Latency Goal:**
- **Async / Background Jobs:**
- **Security & Compliance:**

## 2. Chosen Stack

| Layer | Chosen Technology | Why It Sits Here | Alternative Considered |
|---|---|---|---|
| Frontend | | | |
| CDN / Edge | | | |
| Proxy | | | |
| Backend | | | |
| Auth | | | |
| Database | | | |
| Cache | | | |
| Queue | | | |
| Cloud / CI/CD | | | |
| Monitoring | | | |

## 3. What We Intentionally Skipped (And When to Add It)
- **Skipped:** `e.g., Kubernetes` → **Revisit when:** `e.g., >5 independent microservices`
- **Skipped:** `e.g., Kafka` → **Revisit when:** `e.g., >10K events/sec or replayable logs needed`

## 4. Architecture Diagram

```mermaid
flowchart LR
  User["Client"] --> Proxy["Reverse Proxy"]
  Proxy --> API["Backend API"]
  API <--> DB["Database"]
```

## 5. Critical Round-Trip Flow
1. `Client → Proxy` (`OUT`):
2. `Proxy → API` (`OUT`):
3. `API → DB` (`OUT`):
4. `DB → API` (`RETURN`):
5. `API → Client` (`RETURN`):

## 6. Key Risks & Guardrails
- [ ] Auth & RBAC verified server-side
- [ ] Rate limiting enabled on public & login endpoints
- [ ] Backups & restore tested
- [ ] Monitoring alerts configured for 5xx rate & p95 latency
