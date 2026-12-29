# hiremind-ai-docs

Engineering documentation for **HireMind AI**: AI-powered hiring, resume parsing and candidate evaluation platform.

This repo is the **source of truth** for system architecture, service responsibilities, API contracts, architectural decisions (ADRs), cross-repo task records and incident reports.

| Repository | Stack | Local port |
|---|---|---|
| [`hiremind-ai-frontend`](https://github.com/kamran-shabbir/hiremind-ai-frontend) | React · TypeScript · Vite | 5173 |
| [`hiremind-ai-backend`](https://github.com/kamran-shabbir/hiremind-ai-backend) | NestJS · PostgreSQL · Redis | 3000 |
| [`hiremind-ai-service`](https://github.com/kamran-shabbir/hiremind-ai-service) | FastAPI · Python | 8000 |

## Running locally (3 terminals)

### 1. AI service (`hiremind-ai-service`, port `8000`)
```bash
cd ../ai-service
cp .env.example .env
uv run uvicorn app.main:app --reload --port 8000
```
Health: `http://localhost:8000/health` · Docs: `http://localhost:8000/docs`

### 2. Backend (`hiremind-ai-backend`, port `3000`)
```bash
cd ../backend
cp .env.example .env
# Optional right now (required once DB/queue modules are added):
# docker compose up -d
npm run start:dev
```
Health: `http://localhost:3000/api/v1/health` · Swagger: `http://localhost:3000/api/docs`

### 3. Frontend (`hiremind-ai-frontend`, port `5173`)
```bash
cd ../frontend
cp .env.example .env.local
npm run dev
```
App: `http://localhost:5173`

## Contents
| Path | Purpose |
|---|---|
| [architecture/system-overview.md](architecture/system-overview.md) | System architecture, data flow, auth, deployment |
| [contracts/](contracts/) | OpenAPI specs. **Change these first** before any API change |
| [adr/](adr/) | Architecture Decision Records |
| [tasks/](tasks/) | Cross-repo task records (`HM-NNN.md`) |
| [incidents/](incidents/) | Post-incident reports |

## Validating contracts
```bash
npx @redocly/cli lint contracts/*.openapi.yaml
```

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). The same branch model as the code repos: `feature/* → dev → staging → prod`.

## License
[MIT](LICENSE)
