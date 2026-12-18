# hiremind-ai-docs

Engineering documentation for **HireMind AI**: AI-powered hiring, resume parsing and candidate evaluation platform.

This repo is the **source of truth** for system architecture, service responsibilities, API contracts, architectural decisions (ADRs), cross-repo task records and incident reports.

| Repository | Stack | Local port |
|---|---|---|
| [`hiremind-ai-frontend`](https://github.com/kamran-shabbir/hiremind-ai-frontend) | React · TypeScript · Vite | 5173 |
| [`hiremind-ai-backend`](https://github.com/kamran-shabbir/hiremind-ai-backend) | NestJS · PostgreSQL · Redis | 3000 |
| [`hiremind-ai-service`](https://github.com/kamran-shabbir/hiremind-ai-service) | FastAPI · Python | 8000 |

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
