<div align="center">

# 🏗️ stack-architect-skill

**Stop letting AI agents guess your tech stack.**  
Turn any app idea or product plan into a **real-world architecture decision, Mermaid diagram, round-trip request flow, and Day-1 build plan** — *before* a single line of code is written.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Works With](https://img.shields.io/badge/Works%20With-Antigravity%20%7C%20Claude%20Code%20%7C%20Cursor%20%7C%20Copilot-111827.svg)](#installation)
[![Stack Layers](https://img.shields.io/badge/Stack%20Layers-13%20Full--Stack-059669.svg)](references/stack-matrix.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-7c3aed.svg)](#contributing)

</div>

---

## ❌ Without This Skill vs ✅ With `stack-architect`

| Without `stack-architect` | With `stack-architect` |
|---|---|
| Jumps straight into coding with random tools | **Analyzes your real scenario first** (users, traffic, budget, team size) |
| Adds Kubernetes & Kafka to a 100-user MVP | **Explicitly tells you what to SKIP** — and *when* to add it later |
| No clarity on how data moves between layers | **Mermaid diagram + full round-trip request flow** with latency estimates |
| Weak defaults (missing auth, rate limits, ACID) | **Built-in security & scaling guardrails** (JWT, idempotency, TTL, indexes) |
| Messy ad-hoc folders and guesswork | **4-phase Day-1 build roadmap** ready to execute immediately |

---

## ✨ Key Advantages

- **Zero Over-Engineering** — Matches the stack to your *actual* Day-1 scale so you don't burn money or weeks on infrastructure you don't need yet.
- **Full 13-Layer Coverage** — Decisions across Frontend, CDN, Reverse Proxy, Backend API, Auth, Database, Cache, Queue, Containers, Orchestration, Cloud, CI/CD, and Monitoring.
- **Explains *Why*, Not Just *What*** — Every chosen layer includes one clear sentence explaining why it sits in between adjacent services.
- **True Round-Trip Flow Thinking** — Traces requests going **out**, verifications/DB reads **returning**, heavy jobs going **async**, and final responses coming back to the user.
- **6 Proven Production Blueprints** — Pre-calibrated archetypes from solo SaaS MVPs to mission-critical banking systems.
- **Works With Every AI Coding Agent** — Pure Markdown (`SKILL.md`), zero dependencies, zero API keys, instant drop-in install.

---

## 🧠 Example Output Preview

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

👉 See the complete worked analysis: **[`examples/sample-analysis.md`](examples/sample-analysis.md)**

---

## 📦 6 Built-In Real-World Blueprints

| Archetype | Scale | Core Stack |
|---|---|---|
| **Startup MVP / SaaS** | `0 – 10K users` | Next.js • Nginx • Express/FastAPI • JWT • PostgreSQL • Docker |
| **High-Traffic E-Commerce** | `50K – 1M+ users` | Next.js • Nginx LB • Spring Boot • Redis • PostgreSQL • RabbitMQ |
| **AI / ML & RAG API** | `Data-intensive` | React Streaming • Nginx • FastAPI • Redis • `pgvector` • Queue |
| **Enterprise Banking & Fintech** | `Mission-critical` | React • Nginx mTLS • OAuth/OIDC • Spring Boot • Oracle • Kafka |
| **Real-Time Analytics & Events** | `100K+ events/sec` | WebSockets • Express • Kafka • Redis Counters • K8s • Grafana |
| **Portfolio, Blog & Marketing** | `Static / Edge` | HTML/CSS/JS or Next.js SSG • Global CDN • GitHub Actions |

---

## ⚡ Installation

Clone the repository once:

```bash
git clone https://github.com/hetansh21-pro/stack-architect-skill.git
```

Then install into your favorite AI coding tool:

### Antigravity / Claude Code (Agent Skills)
```bash
# Workspace-local skill
mkdir -p .agent/skills
cp -r stack-architect-skill .agent/skills/stack-architect

# Or global skill (Antigravity)
cp -r stack-architect-skill ~/.gemini/antigravity/skills/stack-architect
```

### Cursor / Windsurf / GitHub Copilot / Any AI IDE
Copy the contents of [`SKILL.md`](SKILL.md) (and optionally `references/`) into your rules file:
- **Cursor:** `.cursor/rules/stack-architect.mdc`
- **GitHub Copilot:** `.github/copilot-instructions.md`
- **Windsurf:** `.windsurfrules`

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
├── SKILL.md                      # Main 6-step agent skill instructions
├── references/
│   ├── stack-matrix.md           # Full 13-layer tech decision matrix
│   └── archetypes.md             # 6 real-world production blueprints
├── examples/
│   └── sample-analysis.md        # Worked example: 50K-user food delivery app
├── LICENSE                       # MIT License
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or PR to add new architecture archetypes, worked examples, or decision matrix updates.

## 📄 License

Distributed under the **MIT License** — see [`LICENSE`](LICENSE) for details.  
Built by [@hetansh21-pro](https://github.com/hetansh21-pro).

---

<div align="center">
  <sub>If this skill saves you from over-engineering your next app, consider giving the repo a ⭐!</sub>
</div>
