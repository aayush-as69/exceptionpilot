<p align="center">
  <img src="./public/exceptionpilot-logo.svg" alt="ExceptionPilot" width="96" />
</p>

<h1 align="center">ExceptionPilot</h1>

<p align="center">
  <strong>Explainable invoice exception management for finance teams.</strong><br/>
  Investigate discrepancies, retrieve policy evidence, route approvals, and preserve an auditable decision trail.
</p>

<p align="center">
  <a href="https://github.com/aayush-as69/exceptionpilot/actions/workflows/ci.yml"><img src="https://github.com/aayush-as69/exceptionpilot/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/PostgreSQL-17%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 17 + pgvector" />
  <img src="https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white" alt="Node.js 22" />
</p>

## Table of contents

- [Overview](#overview)
- [Core workflow](#core-workflow)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [AI and RAG](#ai-and-rag)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Scripts](#scripts)
- [API and health endpoints](#api-and-health-endpoints)
- [Testing and CI](#testing-and-ci)
- [Security model](#security-model)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Documentation](#documentation)
- [Project status](#project-status)
- [License](#license)

## Overview

ExceptionPilot is a finance workflow application for investigating invoice exceptions **before they become payment problems**. It connects PO / invoice / goods-receipt matching, deterministic risk analysis, version-aware policy evidence, human approval and an append-only audit trail in one controlled workflow.

> **Scope:** ExceptionPilot is a scoped, single-tenant demonstration. It does not release payments and does not grant an AI model authority to perform financial actions.

## Core workflow

```text
Invoice exception
      │
      ▼
PO / Invoice / GRN matching
      │
      ▼
Deterministic risk factors
      │
      ▼
Version-aware policy retrieval
      │
      ▼
Investigation + evidence packet
      │
      ▼
Human approval
   ┌──┴───────┐
   ▼          ▼
Hold/task   Reject/resolve
   │          │
   └────┬─────┘
        ▼
    Audit trail
```

## Features

| Area | Capability |
|---|---|
| Investigation | Three-way matching, variance/tolerance checks, duplicate indicators and historical cases |
| Risk | Explainable deterministic risk factors and configurable risk weights |
| Policy | Version-aware active/effective policy evidence, policy change preview and activation |
| Retrieval | PostgreSQL full-text + lexical retrieval, with optional pgvector semantic retrieval |
| AI | Optional grounded Gemini/OpenAI answers in the copilot, cited against retrieved evidence |
| Approvals | Role-aware thresholds, separate compliance authority, separation of duties and single-use decisions |
| Workflow | Holds, procurement tasks, unsent vendor communication drafts, escalations and SLA monitoring |
| Audit | Append-only audit trail (PostgreSQL trigger) with before/after state for changes |
| Simulation | Preview sensitive decisions without mutating financial state |
| UI | Responsive workspace, light/dark themes, Ctrl/⌘+K command search, notifications, analytics, in-app API browser and CSV/JSON/PDF exports |
| Security | Backend RBAC (8 roles), digest-only sessions, CSP/security headers, upload validation and canonical-origin checks |

See [docs/features.md](docs/features.md) for the implemented vs. not-implemented checklist.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, `output: 'standalone'`), React 19, TypeScript 5.9 |
| Styling | Tailwind CSS 4, lucide-react icons, Recharts |
| Database | PostgreSQL 17 with the `pgvector` extension, Drizzle ORM 0.45, `pg` |
| Validation | Zod 4 |
| AI (optional) | Gemini (`gemini-embedding-001`, `gemini-2.5-flash`) or OpenAI (`text-embedding-3-small`, `gpt-4.1-mini`) over plain HTTPS |
| Exports | jsPDF |
| Tooling | ESLint 9, `tsx`, Node's built-in test runner |
| Runtime | Node.js 22, Docker (multi-stage, non-root) |

## Architecture

```mermaid
flowchart TB
    UI[Next.js UI<br/>src/app + src/components] --> API["Catch-all API route<br/>src/app/api/[...path]"]
    API --> DISPATCH[Dispatcher + OpenAPI<br/>src/lib/api.ts]
    DISPATCH --> AUTH[Sessions + RBAC<br/>src/lib/auth.ts, domain.ts]
    DISPATCH --> ACTIONS[Workflow actions<br/>src/lib/actions.ts]
    DISPATCH --> INVEST[Investigation<br/>src/lib/investigation.ts]
    DISPATCH --> COPILOT[Copilot<br/>src/lib/copilot.ts]
    COPILOT --> RETRIEVE[Policy retrieval<br/>src/lib/retrieval.ts]
    INVEST --> RETRIEVE
    RETRIEVE -. optional .-> AI[Gemini / OpenAI<br/>src/lib/ai-provider.ts]
    COPILOT -. optional .-> AI
    ACTIONS --> AUDIT[Audit trail<br/>src/lib/audit.ts]
    ACTIONS --> DB[(PostgreSQL + pgvector)]
    RETRIEVE --> DB
    AUDIT --> DB
```

Financial state changes are controlled by backend domain logic, never by the UI. See [docs/architecture.md](docs/architecture.md).

## AI and RAG

AI is optional. The deterministic application is fully usable without an external model.

- **Investigation** always runs the deterministic `mock / deterministic-rules-v1` provider. It reads real records and policy evidence but has no financial tool authority.
- **Retrieval** uses pgvector cosine similarity over 1536-dimension embeddings when a provider is configured and chunks are indexed. Otherwise it falls back to PostgreSQL full-text rank plus lexical overlap.
- **Copilot** answers policy questions with grounded Gemini/OpenAI generation when `AI_PROVIDER` and a matching API key are set; on any provider failure it falls back to showing the cited excerpts and logs an `AI_PROVIDER_FALLBACK` audit event. Prompts that try to bypass approvals or security are refused by a deterministic guard.

The retrieval-grounding confidence score is an evaluation signal, **not a calibrated probability of truth**. It should be recalibrated against a project-specific labeled set before production use.

See [RAG](docs/rag.md), [AI agent](docs/ai-agent.md) and [Evaluation](docs/evaluation.md).

## Getting started

### Prerequisites

- Node.js 22+ and npm
- PostgreSQL 17 with the [`pgvector`](https://github.com/pgvector/pgvector) extension available (the migration runs `CREATE EXTENSION IF NOT EXISTS vector`). The Compose file uses the `pgvector/pgvector:pg17` image.
- Optional: Docker with Compose v2

### Option A: local Node.js

```bash
git clone https://github.com/aayush-as69/exceptionpilot.git
cd exceptionpilot
npm ci
cp .env.example .env          # then edit DATABASE_URL etc.

npx tsx scripts/migrate.ts    # applies drizzle/ migrations + semantic RAG migration
npx tsx scripts/seed.ts       # optional: load the demo workspace
npm run dev
```

Open **http://localhost:3000**.

### Option B: Docker Compose

```bash
cp .env.example .env          # POSTGRES_PASSWORD, APP_ENV and DEMO_MODE must be set
docker compose up --build
```

Compose starts `db` (pgvector/PostgreSQL 17), a one-shot `migrate` service, and `web` on `127.0.0.1:3000`. The `web` service does not forward the AI variables, so semantic RAG is disabled under Compose unless you add them.

### Demo mode

Demo mode is development-only. To explore the seeded workspace with role switching, set:

```dotenv
APP_ENV=development
DEMO_MODE=true
SEED_ON_START=true   # or run `npx tsx scripts/seed.ts` once
```

The seeded accounts cover the finance roles (AP clerk, AP manager, finance manager, finance director, procurement, compliance, auditor, administrator), and roles can be switched from **Settings** while demo mode is on. The demo scenario centres on **INV-1042**, where the invoice exceeds the purchase-order tolerance. Never enable demo mode or seed-on-start on an internet-facing deployment; production startup rejects both.

### Optional: semantic RAG

Set `AI_PROVIDER` (`gemini` or `openai`) and the matching API key, run migrations, then build the embedding index:

```bash
npm run reindex:embeddings
```

## Configuration

Copy [`.env.example`](.env.example) to `.env`. Values are validated at startup by `src/lib/security-policy.ts`.

| Variable | Required | Purpose | Default in code |
|---|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string | none (startup fails) |
| `POSTGRES_PASSWORD` | Compose only | Password for the Compose `db` service | none (Compose fails) |
| `APP_ENV` | Yes | `development` or `production`; must be explicit | none (startup fails) |
| `DEMO_MODE` | Yes | `true`/`false`; demo login and role switching, development only | none (startup fails) |
| `SEED_ON_START` | Prod: must be `false` | Seed the demo workspace on first request | off |
| `APP_ORIGIN` | Production | Canonical HTTPS origin, no path or trailing slash; used for mutation Origin checks | request origin in development |
| `CRON_SECRET` | Production | Bearer secret for `POST /api/cron`, at least 24 characters | none |
| `RATE_LIMITING_MODE` | Production | Must be `gateway` in production (declares an edge rate limiter); `local` for development | none |
| `ADMIN_EMAIL`, `ADMIN_NAME`, `ADMIN_PASSWORD` | For `provision-admin` | Administrator created by `scripts/provision-admin.ts` (password at least 12 characters) | `ADMIN_NAME` defaults to `Workspace Administrator` |
| `AI_PROVIDER` | Optional | `gemini` or `openai` | `gemini` |
| `GEMINI_API_KEY` | With Gemini | Gemini API key (server-side only) | none |
| `OPENAI_API_KEY` | With OpenAI | OpenAI API key (server-side only) | none |
| `AI_EMBEDDING_MODEL` | Optional | Embedding model override | `gemini-embedding-001` / `text-embedding-3-small` |
| `AI_CHAT_MODEL` | Optional | Generation model override | `gemini-2.5-flash` / `gpt-4.1-mini` |

AI features activate only when `AI_PROVIDER` is set **and** an API key is present.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Next.js dev server |
| `npm run build` | Production build (standalone output) |
| `npm start` | Start the production server |
| `npm run lint` | ESLint |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | Security-policy regression tests (`tests/*.test.ts`) |
| `npm run reindex:embeddings` | Embed active policy chunks that have no embedding yet |
| `npx tsx scripts/migrate.ts` | Apply database migrations |
| `npx tsx scripts/seed.ts` | Load the demo workspace |
| `npx tsx scripts/provision-admin.ts` | Create or reset an administrator and revoke their sessions |
| `python3 scripts/package.py` | Build the allowlisted source archive in `public/` |

## API and health endpoints

| Endpoint | Purpose |
|---|---|
| `/workspace/api-docs` | In-app API browser |
| `/api/openapi` | OpenAPI 3.0 JSON |
| `/health`, `/api/health` | PostgreSQL connectivity health |
| `/ready`, `/api/ready` | Readiness (may initialise the enabled development seed) |

All other `/api/*` routes require a session and a role permission. Full behaviour and permissions: [docs/api.md](docs/api.md).

## Testing and CI

```bash
npm test
npx next typegen
npm run lint
npm run typecheck
npm run build
```

[GitHub Actions](.github/workflows/ci.yml) runs on pushes to `main` and on pull requests with Node.js 22: `npm ci`, `npm audit --audit-level=high`, `npm test`, `npx next typegen`, lint, typecheck and build.

The automated suite covers security policy only. It is **not** a substitute for PostgreSQL integration tests, browser/accessibility checks, retrieval evaluation, Docker runtime tests or an independent security review. See [Testing](docs/testing.md) and [Validation](VALIDATION.md).

## Security model

Protected operations are enforced on the backend:

- no anonymous fallback for protected routes
- backend RBAC and permission checks
- salted scrypt passwords; SHA-256 digest-only session tokens
- HTTP-only SameSite=Lax cookies, Secure in production, eight-hour lifetime
- canonical-origin validation for browser mutations
- security headers and CSP
- upload extension/MIME/UTF-8/size validation
- masked sensitive identifiers
- append-only audit enforcement
- development-only demo role selection

AI retrieval and generation never bypass approval authority. See [Security](docs/security.md) and [Threat model](docs/threat-model.md).

## Deployment

The repository ships a multi-stage [`Dockerfile`](Dockerfile) (Node 22 Alpine, standalone output, non-root user, `/ready` health check) and a local-development [`docker-compose.yml`](docker-compose.yml). There is no hosted deployment configuration in the repo.

For production, explicitly configure `APP_ENV=production`, `DEMO_MODE=false`, `SEED_ON_START=false`, a canonical HTTPS `APP_ORIGIN`, a strong `CRON_SECRET`, `RATE_LIMITING_MODE=gateway` (with a real edge rate limiter), strong database credentials, TLS, controlled administrator provisioning, and tested backups. See [Deployment](docs/deployment.md).

## Project structure

```text
exceptionpilot/
├── src/
│   ├── app/
│   │   ├── api/[...path]/route.ts   # catch-all API → src/lib/api.ts
│   │   ├── api/health/              # /api/health
│   │   ├── health/, ready/          # /health, /ready
│   │   ├── login/                   # sign-in page
│   │   └── workspace/[view]/        # workspace views
│   ├── components/                  # workspace UI, charts, admin, copilot
│   ├── db/                          # Drizzle connection + schema
│   ├── lib/                         # domain, actions, auth, retrieval, AI, audit
│   └── instrumentation.ts           # startup configuration validation
├── drizzle/                         # SQL migrations (0000–0002)
├── scripts/                         # migrate, seed, provision-admin, reindex, package
├── tests/                           # security-policy regression tests
├── docs/                            # technical documentation
├── public/                          # brand assets
├── Dockerfile
└── docker-compose.yml
```

## Documentation

| Guide | Purpose |
|---|---|
| [Documentation index](docs/README.md) | Complete guide map |
| [Architecture](docs/architecture.md) | System boundaries |
| [Database](docs/database.md) | Schema and migrations |
| [Workflows](docs/workflows.md) | Investigation and approval |
| [AI agent](docs/ai-agent.md) | AI provider boundary |
| [RAG](docs/rag.md) | Retrieval and embeddings |
| [Evaluation](docs/evaluation.md) | Grounding evaluation |
| [Security](docs/security.md) | Security controls |
| [Threat model](docs/threat-model.md) | Security analysis |
| [API](docs/api.md) | Endpoint behaviour |
| [Testing](docs/testing.md) | Verification |
| [Features](docs/features.md) | Implemented vs. planned |
| [Deployment](docs/deployment.md) | Deployment guidance |
| [Screenshots](docs/screenshots.md) | Planned screenshot set |
| [Validation](VALIDATION.md) | Recorded checks |

## Project status

**Functional demonstration / development.**

ExceptionPilot's core value is not autonomous finance automation. It is the combination of deterministic financial checks, version-aware evidence retrieval, permission-controlled human decisions and an auditable workflow.

The next production-oriented steps are stronger integration coverage, formal retrieval evaluation, durable background jobs, SSO/MFA, tenant isolation, object storage and independent security review.

## License

MIT License. See [LICENSE](LICENSE).
