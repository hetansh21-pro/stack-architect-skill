# stack-architect-skill

An open-source AI Agent Skill that turns any app idea or product plan into a **real-world, production-ready tech stack decision, architecture diagram, round-trip request flow, and Day-1 build plan** — before a single line of code is written.

Stop letting AI agents blindly pick over-engineered stacks (like Kubernetes + Kafka for a 100-user MVP). Give your agent your plan, and let `stack-architect` analyze the real scenario first.

---

## What It Produces

Given any app idea (e.g., *"Build a SaaS invoicing app for freelancers"* or *"Build a banking ledger API"*), your AI agent automatically outputs:

1. **Real-World Scenario Analysis** (users, scale, read/write ratio, ACID vs eventual consistency, compliance, team size)
2. **Recommended Tech Stack Table** covering Frontend, CDN, Proxy, Backend, Auth, Database, Cache, Queue, Containers, Orchestration, Cloud, CI/CD, and Monitoring
3. **What to Skip For Now** (explicitly prevents over-engineering + tells you *when* to add it later)
4. **Mermaid Architecture Diagram** tailored strictly to your app
5. **Critical Round-Trip Request Flow** (Request OUT → Verification/DB Return → Async Queue → Final Response) with realistic latency estimates
6. **Security & Scaling Guardrails**
7. **4-Phase Day-1 Build Roadmap**

---

## Repository Structure

```text
stack-architect-skill/
├── SKILL.md                      # Main agent skill instructions
├── references/
│   ├── stack-matrix.md           # Full tech decision matrix (when to use vs skip)
│   └── archetypes.md             # 6 real-world production blueprints
├── examples/
│   └── sample-analysis.md        # Worked example: 50K-user food delivery app
├── LICENSE                       # MIT License
└── README.md
```

---

## Installation

### Option 1: Antigravity / Claude Code / Agent Skills
Copy this folder into your global or workspace skills directory:

```bash
git clone https://github.com/hetansh21-pro/stack-architect-skill.git

# Workspace-local skill
mkdir -p .agent/skills
cp -r stack-architect-skill .agent/skills/stack-architect

# Or global skill (adjust path for your tool)
cp -r stack-architect-skill ~/.gemini/antigravity/skills/stack-architect
```

### Option 2: Cursor / Windsurf / Any AI IDE
Add the contents of [`SKILL.md`](SKILL.md) (and reference files) as a rule file (e.g. `.cursor/rules/stack-architect.mdc` or `.github/copilot-instructions.md`).

---

## Example Prompts

- *"I want to build a multi-tenant B2B SaaS app for 2,000 small clinics. Analyze my plan and pick the best stack."*
- *"Design the real-world architecture for a flash-sale sneaker store handling 100K concurrent buyers."*
- *"I'm building an AI PDF chat app in Python with 10K users. Which exact stack should I use and what should I skip?"*

---

## License

MIT — Free to use, fork, and customize for any personal or commercial project.
