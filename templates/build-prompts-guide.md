# Tailored Build Prompts Guide

When `stack-architect` finishes deciding a user's real-world stack, it also generates **4 copy-paste prompts** tailored strictly to *their* exact app so they can build cleanly step-by-step instead of dumping everything into one messy prompt.

---

## Pattern 1 — Project Scaffold & Local Infra
```text
Scaffold a clean [monorepo/repo] for [APP_NAME] using [FRONTEND_STACK] and [BACKEND_STACK].
Create:
- Proper folder structure separating routes, services, models, and schemas
- docker-compose.yml with [ONLY SELECTED SERVICES: e.g., PostgreSQL 16, Redis 7] + healthchecks
- .env.example with all required variables documented
- ESLint / Prettier / Ruff / Formatter config and a basic health check route (/health)
Do not implement business features yet. Keep it minimal and production-ready.
```

## Pattern 2 — Core Backend Vertical Slice
```text
Implement the core backend vertical slice for [PRIMARY_FEATURE] in [BACKEND_STACK] using [DATABASE].
Include:
- Parameterized database schema + indexes for [CORE_TABLES]
- [AUTH_TYPE] auth middleware protecting private routes (verify roles server-side)
- Strict request validation with [Zod / Pydantic / Bean Validation]
- Atomic SQL transaction for [CRITICAL_WRITE_OPERATION] (+ Idempotency-Key if payments/orders)
- Clean error handling returning proper HTTP status codes (400, 401, 403, 404, 409, 500)
```

## Pattern 3 — Frontend UI & API Integration
```text
Build the clean, responsive frontend for [PRIMARY_FEATURE] using [FRONTEND_STACK].
Include:
- Pages/components for [KEY_SCREENS]
- Typed API client pointing to NEXT_PUBLIC_API_URL / VITE_API_URL
- Proper loading skeletons, empty states, and user-friendly error messages
- Secure auth handling matching [HttpOnly cookie / token refresh flow]
Keep UI crisp, minimal, and accessible on desktop and mobile.
```

## Pattern 4 — Hardening, Security & CI/CD
```text
Harden [APP_NAME] for production deployment:
- Add rate limiting on auth and expensive endpoints
- [If Redis selected] Add Cache-Aside with TTL for [HOT_READ_ENDPOINT]
- [If Queue selected] Move [SLOW_JOB] to [RabbitMQ/Kafka] async worker with retry safety
- Add multi-stage Dockerfile running as a non-root user
- Add .github/workflows/ci.yml running install, lint, typecheck, tests, and Docker build
- Write focused unit/integration tests for [CRITICAL_FLOW]
```

---

## Tip for Users
Run **one prompt at a time**, test the result after each phase, and commit cleanly before moving to the next prompt. That produces far cleaner, bug-free apps than asking an AI to build an entire product in one shot.
