# Worked Example — AI PDF Chat / RAG API (`10K Users`)

**User prompt:** *"I want to build an AI PDF chat SaaS app where users upload documents and ask questions with live streaming answers."*

---

## 1. Scenario Summary

| Signal | Analysis |
|---|---|
| Product Type | AI / ML SaaS (RAG Document QA) |
| Expected Scale | ~10K users, ~200 concurrent chats, bursty PDF uploads |
| Read vs Write | Heavy reads (chat queries), async heavy writes (PDF embedding) |
| Consistency | Eventual for document indexing; strict for user credits/quotas |
| Latency & UX | Token-by-token streaming (SSE) so answers feel instant |
| Async Jobs | PDF parsing, chunking, and vector embedding generation |
| Security | Strict per-user quotas, document tenant isolation, rate limits |
| Team & Budget | Small team (1–3 devs), must control LLM API spend |

---

## 2. Recommended Stack

| Layer | Choice | Why |
|---|---|---|
| **Frontend** | React / Next.js | Smooth SSE token streaming chat UI + upload dashboard |
| **Proxy** | Nginx | Rate limiting + disables buffering for SSE streams |
| **Backend** | FastAPI (Python) | Native AI/PDF ecosystem + async I/O + auto Swagger docs |
| **Auth** | JWT + OAuth 2.0 | Quick Google Sign-In + tenant isolation (`user_id` claims) |
| **Database** | PostgreSQL (`pgvector`) | Stores app users, credits, AND vector embeddings in one DB |
| **Cache** | Redis | Per-user daily quota counters + caches repeated prompts |
| **Queue** | RabbitMQ (or Celery) | Runs slow PDF parsing & embedding jobs completely async |
| **Cloud Storage** | AWS S3 / R2 | Durable encrypted storage for uploaded PDF files |
| **Containers / CI** | Docker + GitHub Actions | Reproducible Python builds + auto tests/deploys |

### What to Skip For Now
- **Dedicated Vector DB (Pinecone/Weaviate)** — `pgvector` inside PostgreSQL handles millions of chunks cleanly with zero extra infra bill.
- **Kubernetes** — Unnecessary for 1–3 devs; deploy simple managed containers first.

---

## 3. Architecture Diagram

```mermaid
flowchart LR
  User["React Chat UI"] --> Proxy["Nginx (SSE + Rate Limit)"]
  Proxy --> API["FastAPI (Python)"]
  API <--> Redis["Redis (Quotas + Cache)"]
  API <--> PG["PostgreSQL + pgvector"]
  API --> Queue["RabbitMQ"]
  Queue --> Worker["PDF Chunk & Embed Worker"]
  Worker --> PG
  API --> S3["S3 Object Storage"]
```

---

## 4. Critical Round-Trip Flow (`POST /api/chat`)

1. `UI → Nginx` (**Blue**, ~10ms): User asks *"Summarize section 3 of my contract"*.
2. `Nginx → FastAPI` (**Blue**, ~2ms): Passes rate limit check; disables SSE proxy buffering.
3. `FastAPI → Redis` (**Blue**, ~1ms): Checks user quota & repeated prompt cache.
4. `Redis → FastAPI` (**Green**, ~1ms): `quotaLeft: 38`, cache miss → run RAG.
5. `FastAPI → pgvector` (**Blue**, ~26ms): Cosine similarity search filtered by `user_id`.
6. `pgvector → FastAPI` (**Green**, ~5ms): Returns top 4 matching document chunks.
7. `FastAPI → UI` (**Green**, SSE stream): Streams grounded answer tokens live to browser!

---

## 5. Key Guardrails
- Always filter vector queries by `WHERE user_id = $1` so User A never sees User B's PDFs.
- Enforce per-user daily token/request caps in Redis to protect API bills.
- Validate uploaded PDF size & MIME type before storing to S3.
