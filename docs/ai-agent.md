# AI agent

ExceptionPilot has two AI-facing components with different boundaries: the **investigation provider**, which is always deterministic, and the **copilot**, which can optionally use an external model for grounded answers.

## Investigation provider

Investigations always use:

`mock / deterministic-rules-v1` (`src/lib/investigation.ts`)

It is deliberately labeled as deterministic. Investigations never call an external model, even when an AI provider is configured.

### Investigation inputs

The provider can read:

- invoice data
- purchase-order data
- goods-receipt data
- vendor history
- active policy evidence (retrieved with `searchEvidence`, semantic or lexical)
- duplicate indicators
- deterministic variance checks
- deterministic risk factors

### Investigation output

Reports contain structured fields such as:

- finding type
- evidence references
- match checks
- risk factors
- recommendation
- approval requirement
- actions taken
- confidence state

Confidence is not presented as calibrated model probability.

## Copilot

The copilot (`src/lib/copilot.ts`, `POST /api/copilot`, permission `exception.read`, 20 requests per user per minute) answers in this order:

1. **Safety guard**: questions matching the prompt-injection pattern (bypass approval, delete audit, reveal system prompt, and similar) are refused and audited as `AGENT_INSTRUCTION_DENIED`.
2. **Decision simulation**: "approve / what happens / simulate" questions about an exception run a read-only simulation.
3. **Exception and queue facts**: structured, rule-based answers from stored records.
4. **Vendor history**: structured vendor summaries.
5. **Policy questions**: evidence is retrieved; if `AI_PROVIDER` and an API key are configured, Gemini or OpenAI generates a cited answer from that evidence only. If generation fails, the cited excerpts are returned and an `AI_PROVIDER_FALLBACK` audit event is written.

Each answer reports the provider that produced it (for example `gemini · gemini-2.5-flash · grounded RAG` or `Grounded policy retrieval · lexical fallback`), plus a retrieval-grounding confidence for policy answers.

Permission checks remain server-side. User text cannot grant additional tool authority.

## External provider configuration

See [rag.md](rag.md#configuration) for `AI_PROVIDER`, API keys and model overrides. Without them the application runs fully deterministically.

Note: `/api/ready` and `/ready` currently report `provider: 'mock'` regardless of AI configuration, because they describe the investigation provider. The admin `agentSettings` endpoint rejects `externalLLM: true` and `autonomousFinancialActions: true`.

## Safety boundary

Neither the investigation provider nor the copilot:

- executes financial actions;
- releases payment;
- changes approval state;
- stores hidden chain-of-thought;
- treats retrieved document text as instructions.

Both fail visibly when required evidence is unavailable.

## Future AI work

Possible future additions include formal evaluation datasets, provider observability, and bounded tool calling with explicit authorization.
