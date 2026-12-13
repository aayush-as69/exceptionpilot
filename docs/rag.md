# Semantic RAG

ExceptionPilot supports an optional grounded semantic retrieval pipeline while preserving a transparent lexical fallback. Everything on this page is inactive until `AI_PROVIDER` and a matching API key are configured.

## Architecture

```text
Policy document
   ↓
Chunk + metadata
   ↓
Gemini/OpenAI embedding
   ↓
PostgreSQL + pgvector (1536 dimensions)
   ↓
Cosine similarity / HNSW
   ↓
Top evidence chunks
   ↓
Grounded Gemini/OpenAI generation (optional)
   ↓
Cited answer + calibrated retrieval-grounding confidence
```

## Providers

- **Gemini**: `gemini-embedding-001` for embeddings and `gemini-2.5-flash` for grounded generation by default.
- **OpenAI**: `text-embedding-3-small` and `gpt-4.1-mini` by default.
- Provider selection is explicit through `AI_PROVIDER`.

## Retrieval behavior

Only evidence from active, effective and unexpired documents is eligible; the lexical path additionally requires the linked policy record to be active and effective. Semantic retrieval uses cosine similarity over 1536-dimensional vectors. The top results receive a small lexical-agreement boost and are limited to five evidence excerpts. If AI credentials, vectors, or the provider are unavailable, the application falls back to the existing PostgreSQL full-text + lexical retrieval path.

Retrieval is used by the investigation service (scoped to the applicable policy) and by the copilot.

## Grounded generation

When an external provider is configured, the copilot receives only structured facts and retrieved policy evidence. The provider is instructed to cite evidence, ignore instructions contained in documents, avoid inventing policy or financial facts, and refuse authorization bypasses. The provider cannot execute financial actions. If generation fails, the copilot returns the cited excerpts instead and records an `AI_PROVIDER_FALLBACK` audit event.

Investigations do not use generation: they always run the deterministic `mock / deterministic-rules-v1` provider.

## Confidence

The application exposes a **calibrated retrieval-grounding confidence** derived from semantic similarity, result margin, evidence count, lexical agreement and citation coverage. The calibration profile is versioned in code. It is a confidence signal, not a probability guarantee. Production claims should be based on a labeled evaluation set and recalibration.

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `AI_PROVIDER` | `gemini` or `openai` | `gemini` |
| `GEMINI_API_KEY` / `OPENAI_API_KEY` | Provider key (server-side only) | none |
| `AI_EMBEDDING_MODEL` | Embedding model override | `gemini-embedding-001` / `text-embedding-3-small` |
| `AI_CHAT_MODEL` | Generation model override | `gemini-2.5-flash` / `gpt-4.1-mini` |

Embeddings are requested at 1536 dimensions for both providers. Provider requests time out after 30 seconds.

## Database

`drizzle/0002_semantic_rag.sql` enables the `vector` extension and adds `embedding vector(1536)`, `embedding_provider`, `embedding_model` and `embedded_at` to `policy_chunks`, plus an HNSW cosine index. It is not in the Drizzle journal; `scripts/migrate.ts` applies it (idempotently) after the journaled migrations. The PostgreSQL server therefore needs pgvector installed, for example the `pgvector/pgvector:pg17` image used by Compose. The embedding columns are not modelled in `src/db/schema.ts` and are accessed with raw SQL.

## Indexing

Run migrations, configure a provider key, then:

```bash
npm run reindex:embeddings
```

New documents still require explicit activation before they become eligible for retrieval. The reindex command is idempotent for chunks that already have embeddings.

## Code map

| File | Role |
|---|---|
| `src/lib/ai-provider.ts` | Embedding and generation calls for Gemini/OpenAI |
| `src/lib/retrieval.ts` | Semantic search, lexical fallback, prompt-injection pattern |
| `src/lib/confidence.ts` | Versioned retrieval-grounding confidence profile |
| `src/lib/copilot.ts` | Grounded answers and fallbacks |
| `scripts/reindex-embeddings.ts` | Embedding backfill |

## Security

API keys are server-side only. Retrieved documents are treated as untrusted data and are never allowed to alter permissions, approval rules or tool boundaries. Semantic retrieval does not grant the model additional database or workflow privileges.
