# System Overview: HireMind AI

> AI-powered hiring, resume parsing and candidate evaluation platform.

## Architecture
```mermaid
flowchart LR
  U["User (browser)"] --> FE["hiremind-ai-frontend<br/>React SPA"]
  FE -->|"HTTPS /api/v1 (JWT)"| BE["hiremind-ai-backend<br/>NestJS API"]
  BE --> PG[("PostgreSQL")]
  BE --> RD[("Redis / BullMQ")]
  BE -->|"HTTP /api/v1 (X-Internal-Api-Key)"| AI["hiremind-ai-service<br/>FastAPI"]
  AI --> LLM["LLM provider(s)"]
```

## Service responsibilities
| Service | Owns | Never does |
|---|---|---|
| Frontend | UI, client validation, server-state caching, accessibility | Business rules, direct AI calls, secrets |
| Backend | Auth (JWT + refresh), RBAC, business logic, persistence, file intake, job orchestration, AI orchestration | LLM prompting / ML logic |
| AI service | Prompting, model/provider abstraction, document processing, structured AI outputs, evals | User auth, persistence of business data |

## Data flow (typical AI feature)
1. Frontend uploads data or sends a request to the backend (JWT).
2. The backend validates it, persists a record (`PENDING`) and enqueues a BullMQ job.
3. The worker calls the AI service with the internal key, then stores the structured result (`COMPLETED`/`FAILED`).
4. Frontend polls or subscribes for status and renders the result.

## Authentication
- **User → backend:** short-lived JWT access token (Bearer) plus a rotating refresh token.
- **Backend → AI service:** shared secret in `X-Internal-Api-Key`; the AI service isn't publicly exposed.

## Error envelope (all services)
```json
{ "error": { "code": "NOT_FOUND", "message": "Human readable", "details": {}, "requestId": "uuid" } }
```
`X-Request-Id` is propagated frontend → backend → AI service for tracing.

## Environments & deployment
| Branch | Environment | Deploy |
|---|---|---|
| `dev` | development | automatic after CI (once configured) |
| `staging` | staging | automatic after CI (once configured) |
| `prod` | production | manual approval only |

Hosting isn't configured yet. Candidates: Vercel (frontend), Render/Railway/Fly.io (backend, AI), Neon/Supabase (Postgres), Upstash (Redis).

## Local development ports
| Service | Port |
|---|---|
| Frontend | 5173 |
| Backend | 3000 |
| AI service | 8000 |
| PostgreSQL | 5432 |
| Redis | 6379 |
