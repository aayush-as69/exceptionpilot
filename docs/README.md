# ExceptionPilot Documentation

Technical documentation for the finance exception investigation and approval platform.

## Documentation map

| Document | Purpose |
|---|---|
| [architecture.md](architecture.md) | Application and domain architecture |
| [database.md](database.md) | PostgreSQL schema, migrations and financial precision |
| [workflows.md](workflows.md) | Investigation, approval, hold and resolution flows |
| [ai-agent.md](ai-agent.md) | Deterministic investigation provider and optional grounded copilot |
| [rag.md](rag.md) | Policy retrieval, pgvector, lexical fallback and provider configuration |
| [evaluation.md](evaluation.md) | Retrieval grounding evaluation and confidence calibration |
| [security.md](security.md) | Authentication, authorization, sessions and headers |
| [threat-model.md](threat-model.md) | Assets, attack surfaces, mitigations and residual risk |
| [api.md](api.md) | Endpoint behavior and permission boundaries |
| [testing.md](testing.md) | Automated and manual verification |
| [deployment.md](deployment.md) | Local, Docker and production deployment |
| [features.md](features.md) | Implemented, partial and planned functionality |
| [screenshots.md](screenshots.md) | Planned screenshot set (none captured yet) |
| [../VALIDATION.md](../VALIDATION.md) | Recorded validation runs |

Start with the [project README](../README.md) for setup and configuration.

## Architecture principle

Financial decisions are deterministic and permission-controlled. Retrieval provides evidence; AI generation does not receive permission to release payments or bypass approval controls.

## Evidence principle

Policy answers must remain tied to versioned stored evidence. Retrieval confidence is an evaluation signal, not a probability that an answer is true. Recalibrate it against a project-specific labeled set before production use.

## Source-of-truth rule

Code, migrations, tests and the validation report are authoritative. Do not document future roadmap items as implemented.