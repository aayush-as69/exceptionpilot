# Database

ExceptionPilot stores operational, financial, workflow, policy, and audit data in PostgreSQL through Drizzle ORM.

## Core schema

The schema is defined in `src/db/schema.ts`.

It covers:

- users and sessions
- vendors
- purchase orders
- goods receipts
- invoices
- exceptions
- approvals
- tasks
- notifications
- documents
- policy chunks
- policies
- audit events
- agent runs
- communications
- feedback
- settings
- playbooks

The semantic RAG migration adds `embedding vector(1536)`, `embedding_provider`, `embedding_model` and `embedded_at` columns to `policy_chunks`, with an HNSW cosine index. These columns are managed with raw SQL and are not modelled in `schema.ts`.

## Financial precision

Financial values use **integer paise**, not floating-point numbers.

Tolerance comparisons cross-multiply before comparison so that percentage checks remain deterministic.

## Data integrity

Foreign keys and indexes support common lookups across vendor, owner, status, risk, deadline, document, and audit history.

Session tokens are stored as SHA-256 digests rather than raw session values.

## Documents and policies

Policy sources are versioned.

A policy points to the active source while previous sources can be archived. Uploaded documents begin as drafts and require explicit activation.

## Audit data

Audit records include before/after values for configuration and workflow changes.

An append-only PostgreSQL trigger prevents ordinary application-level deletion or mutation of audit rows.

This is an audit integrity control, not a guarantee against a database superuser.

## Migrations

```bash
npx tsx scripts/migrate.ts
```

| File | Applied by | Purpose |
|---|---|---|
| `drizzle/0000_option_b.sql` | Drizzle migrator (journal) | Core schema |
| `drizzle/0001_append_only_audit.sql` | Drizzle migrator (journal) | Append-only audit trigger |
| `drizzle/0002_semantic_rag.sql` | `scripts/migrate.ts` after the journal, idempotent | pgvector extension, embedding columns and index |

The database server must have the pgvector extension available (Compose uses `pgvector/pgvector:pg17`). Use this on a fresh database.

Load the demo workspace with `npx tsx scripts/seed.ts`, or let it seed automatically when demo mode or `SEED_ON_START=true` is enabled in development. Drizzle Kit is configured in `drizzle.config.ts` (requires `DATABASE_URL`).

The preview database was originally push-bootstrapped and had the audit guard applied separately. Do not blindly replay the initial migration over an already-pushed, unbaselined database.

## Deliberate scope

The demo uses typed JSONB line items instead of a fully normalized item/version/risk-history model.

A production implementation would normally add durable temporal history, stronger tenancy boundaries, backup/restore procedures, and migration rehearsal.
