# AGENTS.md: hiremind-ai-docs

Engineering docs for **HireMind AI** (task prefix `HM`). Follow the global skills `multi-repo-orchestrator` and `git-guardian`.

- Contracts in `contracts/` are the source of truth. Update them first and lint with `npx @redocly/cli lint contracts/*.openapi.yaml`.
- New decisions go in `adr/NNNN-*.md`; cross-repo tasks go in `tasks/HM-NNN.md`.
