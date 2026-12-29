<div align="center">

![stack-architect-skill banner](assets/banner-editorial.svg)

# stack-architect-skill

**Stop letting AI agents guess your tech stack.**

Turn any app idea into a real-world architecture decision, Mermaid diagram, round-trip request flow, scaling guide, and 4 copy-paste build prompts — *before* coding starts.

[![MIT](https://img.shields.io/badge/License-MIT-1F1D1A.svg?style=flat-square)](LICENSE)
[![Layers](https://img.shields.io/badge/Layers-13-5C7C6B.svg?style=flat-square)](references/stack-matrix.md)
[![Blueprints](https://img.shields.io/badge/Blueprints-6-4D6B82.svg?style=flat-square)](references/archetypes.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-C96442.svg?style=flat-square)](#contributing)

<sub>Works with Antigravity · Claude Code · Cursor · Copilot · Windsurf</sub>

</div>

---

## Why Use This?

| ❌ Without | ✅ With `stack-architect` |
|---|---|
| Random guessed tools | **Real-world scenario analysis first** |
| K8s & Kafka on tiny MVPs | **Explicitly tells you what to SKIP** |
| Unclear data flow | **Mermaid diagram + round-trip flow** |
| Missing auth / limits | **Security & scaling guardrails** |
| One messy build prompt | **4 tailored copy-paste build prompts** |

---

## What's Inside

- **[`SKILL.md`](SKILL.md)** — Core 7-step agent skill workflow
- **[`references/stack-matrix.md`](references/stack-matrix.md)** — 13-layer tech decision matrix
- **[`references/archetypes.md`](references/archetypes.md)** — 6 real-world production blueprints
- **[`references/scaling-playbook.md`](references/scaling-playbook.md)** — `0 → 1M+` users upgrade guide
- **[`references/security-checklist.md`](references/security-checklist.md)** — Production launch checklist
- **[`templates/build-prompts-guide.md`](templates/build-prompts-guide.md)** — 4 step-by-step build prompt patterns
- **[`templates/architecture-doc-template.md`](templates/architecture-doc-template.md)** — Reusable ADR template
- **[`templates/docker-compose.starter.yml`](templates/docker-compose.starter.yml)** — Local Postgres + Redis + RabbitMQ
- **[`examples/sample-analysis.md`](examples/sample-analysis.md)** — Food delivery app (`50K users`)
- **[`examples/ai-rag-api.md`](examples/ai-rag-api.md)** — AI PDF Chat / RAG API (`10K users`)

---

## Scaling Playbook

| Stage | When to Use |
|---|---|
| **0 – 1K users** | 1 App + PostgreSQL + CDN |
| **1K – 10K users** | Add Nginx + Docker + backups |
| **10K – 100K users** | Add Redis + RabbitMQ + replica |
| **100K – 1M+ users** | Add Kafka + K8s + Grafana |

👉 Full diagnostics: [`references/scaling-playbook.md`](references/scaling-playbook.md)

---

## Example Architecture

```mermaid
flowchart TD
  User["Client (Next.js)"] --> CDN["Cloudflare CDN"]
  CDN --> Proxy["Nginx Proxy"]
  Proxy --> API["Backend API"]
  API <--> Auth["JWT / OAuth"]
  API <--> Cache["Redis Cache"]
  API <--> DB["PostgreSQL DB"]
  API --> Queue["RabbitMQ"]
  Queue --> Worker["Async Worker"]
```

*(Uses vertical top-to-bottom layout so it reads clearly on mobile screens too.)*

---

## Quick Install

```bash
git clone https://github.com/hetansh21-pro/stack-architect-skill.git
```

**Antigravity / Claude Code**
```bash
mkdir -p .agent/skills
cp -r stack-architect-skill .agent/skills/stack-architect
```

**Cursor / Windsurf / Copilot**  
Copy [`SKILL.md`](SKILL.md) into:
- Cursor → `.cursor/rules/stack-architect.mdc`
- Copilot → `.github/copilot-instructions.md`
- Windsurf → `.windsurfrules`

**Local Backend Starter**
```bash
docker compose -f stack-architect-skill/templates/docker-compose.starter.yml up -d
```

---

## Try These Prompts

```text
Build a B2B SaaS app for 2,000 clinics.
Use stack-architect to pick the stack,
show what to skip, and give build prompts.
```

```text
Design a flash-sale sneaker store for
100K concurrent buyers with full diagram
and Day-1 roadmap.
```

---

## Repo Layout

```text
stack-architect-skill/
├── assets/banner-editorial.svg
├── references/
│   ├── stack-matrix.md
│   ├── archetypes.md
│   ├── scaling-playbook.md
│   └── security-checklist.md
├── templates/
│   ├── build-prompts-guide.md
│   ├── architecture-doc-template.md
│   └── docker-compose.starter.yml
├── examples/
│   ├── sample-analysis.md
│   └── ai-rag-api.md
├── SKILL.md
├── LICENSE
└── README.md
```

---

## Contributing

PRs and issues are welcome! Add new blueprints, examples, or stack tips anytime.

## License

**MIT** — Built by [@hetansh21-pro](https://github.com/hetansh21-pro).

<div align="center">
  <sub>If this helps you build better apps, give it a ⭐!</sub>
</div>
