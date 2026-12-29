<div align="center">

![stack-architect-skill banner](assets/banner-editorial.svg)

# 🏗️ stack-architect-skill

**Stop letting AI agents guess your tech stack.**  
Turn any app idea or product plan into a **real-world architecture decision, Mermaid diagram, round-trip request flow, security checklist, and Day-1 build plan** — *before* a single line of code is written.

[![License: MIT](https://img.shields.io/badge/License-MIT-1F1D1A.svg?style=flat-square)](LICENSE)
[![Works With](https://img.shields.io/badge/Works%20With-Antigravity%20%7C%20Claude%20Code%20%7C%20Cursor%20%7C%20Copilot-C96442.svg?style=flat-square)](#installation)
[![Stack Layers](https://img.shields.io/badge/Stack%20Layers-13%20Full--Stack-5C7C6B.svg?style=flat-square)](references/stack-matrix.md)
[![Blueprints](https://img.shields.io/badge/Blueprints-6%20Production--Ready-4D6B82.svg?style=flat-square)](references/archetypes.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-8C7B65.svg?style=flat-square)](#contributing)

</div>

---

## ❌ Without This Skill vs ✅ With `stack-architect`

| Without `stack-architect` | With `stack-architect` |
|---|---|
| Jumps straight into coding with random tools | **Analyzes your real scenario first** (users, traffic, budget, team size) |
| Adds Kubernetes & Kafka to a 100-user MVP | **Explicitly tells you what to SKIP** — and *when* to add it later |
| No clarity on how data moves between layers | **Mermaid diagram + full round-trip request flow** with latency estimates |
| Weak defaults (missing auth, rate limits, ACID) | **Built-in security & scaling guardrails** (JWT, idempotency, TTL, indexes) |
| Messy ad-hoc folders and guesswork | **4-phase Day-1 build roadmap** + ready-to-run `docker-compose` starter |

---

## 🧰 Everything Included in This Repo

| Resource | What It Gives You |
|---|---|
| **[`SKILL.md`](SKILL.md)** | Core 7-step AI agent skill (Scenario → Stack → Diagram → Flow → Security → Roadmap → Build Prompts) |
| **[`references/stack-matrix.md`](references/stack-matrix.md)** | Full 13-layer comparison matrix — when to pick vs avoid each tech |
| **[`references/archetypes.md`](references/archetypes.md)** | 6 proven production blueprints (MVP, E-Commerce, AI/RAG, Banking, Real-Time, Static) |
| **[`references/scaling-playbook.md`](references/scaling-playbook.md)** | Stage-by-stage guide (`0 → 1K → 10K → 100K → 1M+`) + bottleneck diagnostic table |
| **[`references/security-checklist.md`](references/security-checklist.md)** | Production launch checklist (Auth, Rate Limits, SQL Safety, Backups, 4 Golden Signals) |
| **[`templates/build-prompts-guide.md`](templates/build-prompts-guide.md)** | **NEW:** 4 copy-paste build prompt patterns to turn any plan into clean code |
| **[`templates/architecture-doc-template.md`](templates/architecture-doc-template.md)** | Copy-paste **Architecture Decision Record (ADR)** template for any team repo |
| **[`templates/docker-compose.starter.yml`](templates/docker-compose.starter.yml)** | 1-command local backend starter (**PostgreSQL 16 + Redis 7 + RabbitMQ + UI**) |
| **[`examples/sample-analysis.md`](examples/sample-analysis.md)** | Worked Example #1: **Food Delivery App (`50K users`)** |
| **[`examples/ai-rag-api.md`](examples/ai-rag-api.md)** | Worked Example #2: **AI PDF Chat / RAG API (`10K users`)** |

---

## 📈 Scaling Playbook Preview

| Stage | Scale | Upgrade Only When Needed |
|---|---|---|
| **Stage 1: MVP** | `0 – 1K users` | 1 App Container + PostgreSQL + CDN + GitHub Actions |
| **Stage 2: Traction** | `1K – 10K users` | Add **Nginx Proxy** + **Docker** + daily automated DB backups |
| **Stage 3: Growth** | `10K – 100K users` | Add **Redis** cache + **RabbitMQ** async queue + DB read replica |
| **Stage 4: Scale** | `100K – 1M+ users` | Add **Kafka** + **Kubernetes** + **Prometheus & Grafana** alerts |

👉 Full diagnostic table: **[`references/scaling-playbook.md`](references/scaling-playbook.md)**

---

## 🧠 Example Architecture Preview

When you ask: *"I want to build a food delivery app for 50K users and 500 restaurants."*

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

## ⚡ Quick Start & Installation

```bash
git clone https://github.com/hetansh21-pro/stack-architect-skill.git
```

### 1. Antigravity / Claude Code (Agent Skills)
```bash
# Workspace-local skill
mkdir -p .agent/skills
cp -r stack-architect-skill .agent/skills/stack-architect

# Or global skill (Antigravity)
cp -r stack-architect-skill ~/.gemini/antigravity/skills/stack-architect
```

### 2. Cursor / Windsurf / GitHub Copilot
Copy [`SKILL.md`](SKILL.md) (and `references/`) into your IDE rules file:
- **Cursor:** `.cursor/rules/stack-architect.mdc`
- **GitHub Copilot:** `.github/copilot-instructions.md`
- **Windsurf:** `.windsurfrules`

### 3. Boot Local Backend Infra in 1 Command
```bash
docker compose -f stack-architect-skill/templates/docker-compose.starter.yml up -d
```
Starts **PostgreSQL 16** (`:5432`), **Redis 7** (`:6379`), and **RabbitMQ** (`:5672` + Management UI `:15672`).

---

## 💬 Example Prompts to Try

```text
I want to build a multi-tenant B2B SaaS app for 2,000 small clinics.
Analyze my plan with stack-architect and pick the best real-world stack.
```

```text
Design a flash-sale sneaker store handling 100K concurrent buyers.
Tell me what tech to use, why each layer sits there, and what to skip.
```

```text
I'm building an AI PDF chat app in Python for 10K users.
Give me the architecture diagram, round-trip flow, and Day-1 build plan.
```

---

## 📂 Repository Structure

```text
stack-architect-skill/
├── assets/
│   └── banner-editorial.svg                # Editorial illustrated banner (warm paper palette)
├── references/
│   ├── stack-matrix.md                 # Full 13-layer tech decision matrix
│   ├── archetypes.md                   # 6 real-world production blueprints
│   ├── scaling-playbook.md             # 0 → 1M+ users upgrade guide
│   └── security-checklist.md           # Launch security & reliability checklist
├── templates/
│   ├── build-prompts-guide.md          # 4 ready-to-copy AI build prompt patterns
│   ├── architecture-doc-template.md    # Reusable ADR template
│   └── docker-compose.starter.yml      # Local Postgres + Redis + RabbitMQ
├── examples/
│   ├── sample-analysis.md              # Food delivery app (50K users)
│   └── ai-rag-api.md                   # AI PDF Chat / RAG API (10K users)
├── SKILL.md                            # Core 6-step agent skill instructions
├── LICENSE                             # MIT License
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! Open an issue or PR to add new architecture archetypes, worked examples, language templates, or decision matrix improvements.

## 📄 License

Distributed under the **MIT License** — see [`LICENSE`](LICENSE) for details.  
Built by [@hetansh21-pro](https://github.com/hetansh21-pro).

<div align="center">
  <sub>If this repo helps you design better apps without over-engineering, please consider giving it a ⭐!</sub>
</div>
