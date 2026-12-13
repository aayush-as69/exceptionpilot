# Deployment

## Local development

1. Copy `.env.example` to `.env`.
2. Keep the safe local defaults for a non-demo run. To intentionally use the seeded demo workspace, change `DEMO_MODE=true` and `SEED_ON_START=true` while keeping `APP_ENV=development`. The example defaults leave demo access and automatic seeding disabled.

3. Start the local database and application:

```bash
docker compose up --build
```

Compose runs `db` (`pgvector/pgvector:pg17`), a one-shot `migrate` service (`npx tsx scripts/migrate.ts`), then `web` on `127.0.0.1:3000`. The `web` service does not pass `AI_PROVIDER` or API keys through, so add them to its `environment` block if you want semantic RAG under Compose, and run `npm run reindex:embeddings` against the database.

For a non-Docker workflow, install dependencies with `npm ci`, run migrations with `npx tsx scripts/migrate.ts`, seed with `npx tsx scripts/seed.ts`, then run `npm run dev`. Your PostgreSQL server needs the pgvector extension.

## Production configuration

Do not use the development defaults for an internet-facing service. Set all production values explicitly:

```text
APP_ENV=production
DEMO_MODE=false
SEED_ON_START=false
DATABASE_URL=<production database URL>
POSTGRES_PASSWORD=<strong unique secret>
CRON_SECRET=<at least 24 characters of random secret>
APP_ORIGIN=https://your-canonical-host.example
RATE_LIMITING_MODE=gateway
# Optional semantic RAG
AI_PROVIDER=gemini|openai
GEMINI_API_KEY=<secret> or OPENAI_API_KEY=<secret>
```

Startup validation rejects missing application mode, demo mode enabled in production, automatic startup seeding, missing database configuration, missing or invalid canonical HTTPS origin, a missing/short production cron secret, and production without `RATE_LIMITING_MODE=gateway`.

Provision an administrator using the controlled script (reads `ADMIN_EMAIL`, `ADMIN_PASSWORD` with at least 12 characters, and optional `ADMIN_NAME`; revokes that user's existing sessions):

```bash
npx tsx scripts/provision-admin.ts
```

Do not reuse seeded demo credentials. Keep PostgreSQL private and rotate every deployment secret through the target platform's secret manager.

## Reverse proxy and rate limits

Terminate TLS at a trusted reverse proxy. The proxy must overwrite forwarded headers, enforce request-body limits, apply distributed rate limiting, log access, and avoid exposing internal services directly. Configure `APP_ORIGIN` to the exact public origin, without a path or trailing slash. The application does not trust `x-forwarded-host` for origin validation.

Production startup requires `RATE_LIMITING_MODE=gateway` as an explicit deployment contract. This setting does not install or verify a gateway: the operator must actually configure a trusted edge/proxy to enforce shared distributed limits before routing public traffic. The in-process rate limiter remains only a best-effort secondary control and is not sufficient as the production rate-limit boundary.

## Container image

The `Dockerfile` has three stages (`deps`, `build`, `runner`) on `node:22-alpine`. The runner uses Next.js standalone output, runs as a non-root `pilot` user, listens on port 3000 and health-checks `GET /ready`. It bakes in `APP_ENV=production`, `DEMO_MODE=false` and `SEED_ON_START=false`; supply `DATABASE_URL`, `APP_ORIGIN`, `CRON_SECRET` and `RATE_LIMITING_MODE=gateway` at runtime. The build stage uses placeholder values only to satisfy startup validation during `next build`. Run migrations separately (for example with the `deps` stage, as Compose does).

The repository contains no hosted-platform configuration (no Vercel or Render files).

## Docker Compose

Compose is intended for local development. It binds the web port to loopback, requires an explicit database password and explicit application mode, and defaults the canonical origin to localhost for local use. Review and replace all secrets before use.

## Scheduled monitoring

The `POST /api/cron` endpoint runs monitoring when invoked with a strong `CRON_SECRET` bearer token. The repository does not include a durable scheduler or distributed worker; configure an external scheduler and understand that each invocation processes a bounded batch.

## Database operations

Back up PostgreSQL and rehearse restoration before introducing real financial data. Production deployment, database restore, monitoring, and proxy behavior require environment-specific verification and are not claimed by this repository.
