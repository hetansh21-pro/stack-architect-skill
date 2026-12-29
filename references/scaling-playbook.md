# Scaling Playbook: When to Upgrade Your Stack

Don't add complex tools on Day 1. Upgrade **only** when a real bottleneck appears.

---

| Stage | Users / Load | Recommended Stack | What Usually Breaks First | Exact Next Upgrade |
|---|---|---|---|---|
| **Stage 1: MVP** | `0 – 1K users` | 1 App Container + PostgreSQL + CDN + GitHub Actions | Missing indexes or slow queries | Add B-tree indexes + `EXPLAIN ANALYZE` |
| **Stage 2: Traction** | `1K – 10K users` | Add **Nginx Proxy** + **Docker** + automated DB backups | Repeated read queries spiking DB CPU | Add **Redis** cache (TTL 30–300s) + rate limiting |
| **Stage 3: Growth** | `10K – 100K users` | Add **Redis** + **RabbitMQ** (async emails/PDFs) + 2–4 app replicas | Slow third-party APIs & single-server limits | Offload slow work to Queue; add DB **read replica** |
| **Stage 4: Scale** | `100K – 1M+ users` | Add **Kafka** (event streams) + **Kubernetes** + **Prometheus/Grafana** | Hot partitions, deploys, multi-team coordination | Split *only* bottleneck services; auto-scale HPA |

---

## Quick Bottleneck Diagnostic

| Symptom | Root Cause (90% of the time) | First Fix |
|---|---|---|
| API takes `>500ms` on reads | Missing SQL index or N+1 queries | Index foreign/filter columns; batch queries |
| DB CPU pinned at `95%` | Same hot catalog/config read thousands of times | Add Redis Cache-Aside with TTL |
| Checkout hangs for `4–10s` | Sending email / PDF / webhook inline | Push job to RabbitMQ & reply `202 Accepted` |
| Site crashes on viral launch | Single app instance running out of CPU/RAM | Put Nginx LB in front of 3+ stateless containers |
| Deploys drop live user requests | Restarting single container in place | Rolling updates (zero downtime) via PaaS / K8s |
| Costs explode unexpectedly | Uncached LLM/API calls or unindexed logs | Add Redis per-user quotas + strict rate limits |
