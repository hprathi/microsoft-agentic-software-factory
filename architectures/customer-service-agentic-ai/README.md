# Customer Service Agentic AI Platform

**Reference architecture | Version 1.1 | December 2026**

## Executive summary
A governed agentic AI capability embedded in the Dynamics 365 Customer Service operating model. It assists representatives with case triage, summarisation, permission-aware knowledge retrieval, response drafting and narrowly scoped CRM actions. Human representatives retain accountability for customer-facing communication and consequential decisions.

**Status:** Architecture baseline. Detailed logical design, interaction sequences and quality strategy are provided; tenant-specific product validation, detailed implementation design and independent assurance remain outstanding.

## Business outcomes
- Reduce time spent understanding case history.
- Improve consistency and speed of knowledge discovery.
- Assist with response drafting while retaining representative approval.
- Improve routing suggestions and service quality insight.
- Establish auditable, least-privilege agent operations.

## Scope and autonomy boundary
In scope: read-only case context, case summarisation, triage suggestions, knowledge retrieval, draft generation and confirmed allowlisted operations.

Out of scope by default: autonomous customer messaging, refunds/credits, entitlement changes, contractual commitments, unrestricted case closure or any action that bypasses normal CRM authorization.

## Architecture documentation
- [Reference architecture diagrams](diagrams/reference-architecture.md)
- [Microsoft Learn reference library](references/microsoft-learn.md)
- [Detailed solution architecture](architecture/solution-architecture.md)
- [Sequence flows and trust boundaries](architecture/sequence-flows.md)
- [Quality, evaluation and test strategy](assurance/quality-and-test-strategy.md)
- [Architecture review checklist](../../docs/architecture-review-checklist.md)
- [Architecture Decision Records](../../decisions/architecture-decisions.md)

## Microsoft technology responsibilities
| Technology | Responsibility |
|---|---|
| Dynamics 365 Customer Service | Case system of record and representative workspace |
| Copilot Studio | Governed agent/conversation orchestration |
| Azure AI Foundry | Approved model lifecycle and evaluation where required |
| Azure AI Search | Enterprise knowledge retrieval |
| Dataverse | Business data, security and audit |
| API Management + Functions | Bounded, validated business operations |
| Entra ID | Workforce and workload identity |
| Key Vault | Secret/key management where needed |
| Azure Monitor / App Insights / Sentinel | Observability and security operations |

## Key architecture principles
- Treat customer input and retrieved documents as untrusted.
- Enforce record/document authorization independently of model instructions.
- Separate agent capability from workload privilege.
- Use explicit human confirmation for consequential writes.
- Keep CRM as the authoritative business system.
- Provide safe abstention and non-AI fallback paths.
- Measure quality, safety, latency and cost before scaling.

## Open decisions
Confirm channels and authentication; approved knowledge sources and ACL propagation; per-operation identity model; action allowlist; model/region; retention/redaction; numeric NFRs and recovery objectives; licensing, quotas and connector support.

## Disclaimer
This is a reference design, not a deployed solution. Product capabilities, licensing, regional availability and supported integration patterns must be verified for the target tenant.