# ADR-0001: Polyrepo with contract-first APIs

- **Status:** Accepted
- **Date:** 2026-12-18

## Context
HireMind AI consists of a React frontend, a NestJS backend and a Python AI service. They use different toolchains and release cadences, and should be presentable as independent portfolio-quality repositories.

## Decision
- One Git repository per service (`hiremind-ai-frontend`, `hiremind-ai-backend`, `hiremind-ai-service`) plus this docs repo.
- API contracts live as OpenAPI files in `hiremind-ai-docs/contracts` and are changed **before** the implementation.
- Shared branch model `feature/* → dev → staging → prod`, protected branches, CI check `ci` required.
- Cross-repo work uses a shared task ID (`HM-NNN`) and identically named branches in each affected repo.

## Consequences
- ✅ Independent CI/CD, clear ownership, small focused repos.
- ⚠️ Cross-repo changes need coordination (separate PRs, linked descriptions, an integration check).
- ⚠️ Contract drift risk, mitigated by contract-first changes and later contract tests in CI.
