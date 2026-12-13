# Threat model

## Assets

The most important assets are:

- financial records;
- vendor identifiers;
- policy sources;
- approval decisions;
- sessions;
- audit history.

## Trust boundaries

```text
Browser
   │
   ▼
Next.js / API
   │
   ├── Uploaded text
   ├── Retrieval
   ├── Workflow services
   └── Authentication / authorization
           │
           ▼
      PostgreSQL
```

When `AI_PROVIDER` and an API key are configured, the server also calls Gemini or OpenAI for embeddings and grounded copilot answers. This is an additional outbound trust boundary: policy text and user questions leave the deployment, and model output is displayed but never executed.

## Main mitigations

| Threat | Current mitigation |
|---|---|
| Unauthorized financial action | Backend RBAC + workflow authority checks |
| Self-approval | Separation of duties |
| Replay of approval | Single-use transactional decisions |
| SQL injection | Parameterized Drizzle queries |
| XSS | React escaping |
| Cross-origin mutation | Origin checks |
| Oversized JSON | Bounded parsing |
| Malformed uploads | Extension/MIME/UTF-8/size validation |
| Sensitive identifiers in UI | Masking |
| Audit mutation | Append-only database trigger |
| Prompt/tool escalation | Injection-pattern refusal, copilot permission boundary, retrieved text treated as untrusted, no financial tool authority |
| AI provider key exposure | Keys read from server-side environment only |
| Session theft exposure | Expiry + digest-only storage |

## Residual risks

The current demo still has meaningful risks:

- binary uploads are rejected rather than malware-scanned;
- distributed API abuse is not covered by process-local throttling;
- demo credentials must never be used for real data;
- database superusers can bypass application-level audit protections;
- reverse-proxy header handling must be configured safely;
- tenant isolation is not implemented;
- dependency advisories remain in development tooling;
- anomaly detection is deliberately limited;
- when an AI provider is enabled, policy excerpts and questions are sent to that third party.

High risk is a workflow signal, not proof of fraud.

## Production security work

Before real deployment, complete SSO/MFA, secret rotation, tenant isolation, malware scanning, object storage controls, proxy limits, dependency remediation, monitoring, backup/restore drills, penetration testing, and an independent security review.
