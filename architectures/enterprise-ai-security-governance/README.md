# Enterprise AI Security & Governance Reference Architecture

**Reference architecture | Version 1.1 | December 2026**

## Executive summary
A lifecycle control architecture for enterprise solutions using Copilot Studio, Azure AI Foundry, Azure AI Search, Power Platform, Dataverse and Azure integration services. It establishes accountable ownership, identity boundaries, data protection, AI safety, secure integration, release gates and runtime assurance.

**Status:** Architecture baseline. Detailed threat modelling and control/evidence mapping are included; tenant-specific configuration and independent assurance remain outstanding. This is not a legal opinion, certification or claim of completed compliance.

## Scope
Covers use-case intake, risk classification, architecture, build, release, runtime monitoring, material change and retirement. Target outcomes are accountable AI use cases, least-privilege access, defensible data handling, constrained tools, measurable AI quality/safety, auditable release decisions and operational detection/recovery.

## Governance operating model
| Role | Accountability |
|---|---|
| Business owner | Outcomes, process ownership and accepted residual risk |
| Service owner | Service levels, lifecycle, support and budget |
| Solution architect | End-to-end design, integration, NFRs and ADRs |
| Data owner/steward | Classification, quality, access, retention and source approval |
| Security architect | Threat model, identity and security assurance |
| Privacy/legal | DPIA and regulatory interpretation where applicable |
| AI risk owner | Use-case risk, oversight and evaluation criteria |
| Platform operations/SOC | Environments, monitoring, incidents and release controls |

## Architecture documentation
- [Security reference diagrams](diagrams/security-reference-architecture.md)
- [Microsoft Learn reference library](references/microsoft-learn.md)
- [AI and application threat model](security/threat-model.md)
- [Control and evidence matrix](governance/control-evidence-matrix.md)
- [Architecture review checklist](../../docs/architecture-review-checklist.md)
- [Architecture Decision Records](../../decisions/architecture-decisions.md)

## Microsoft technology mapping
| Technology | Responsibility | Tenant validation |
|---|---|---|
| Microsoft Entra ID | Workforce and workload identity | Authentication policies, supported flows, role assignments |
| Power Platform | Environment strategy, DLP, connector governance, ALM | Tenant settings, connector classifications, licensing |
| Copilot Studio | Agent publishing, channels, authentication and tools | Current feature support and environment policies |
| Azure AI Foundry | Model deployment, evaluation and lifecycle | Region, model availability, quotas and safety features |
| Azure AI Search | Indexing, retrieval, filters and source lifecycle | ACL propagation, network and SKU capabilities |
| Dataverse/Dynamics 365 | Business security, auditing and system of record | Role/record/field access and API behaviour |
| API Management/Functions | API ingress, validation, throttling and bounded operations | Identity, network, policy and runtime configuration |
| Key Vault | Secrets/keys and rotation | RBAC, network and managed identity |
| Monitor/App Insights/Sentinel | Diagnostics, correlation, alerts and detection | Diagnostic settings, retention, SIEM integration |

## Lifecycle assurance gates
1. Intake: owner, purpose, users, data categories and autonomy.
2. Risk classification: privacy, security, safety and regulatory applicability.
3. Architecture review: context, data flows, trust boundaries, identities, integration and NFRs.
4. Build assurance: approved sources/models/tools, secure development and evaluation data.
5. Pre-production: threat model, privacy review, penetration/red-team, isolation, load and failure tests.
6. Release: business, security, privacy, platform and operations approvals.
7. Runtime: KPI, safety, quality, cost, incident and access review.
8. Change/retirement: reassess material changes; revoke access and manage data/integration retirement.

## Regulatory considerations
Assess GDPR, EU AI Act, NIS2 and sector-specific obligations only in the context of actual use case, jurisdiction, role in the AI value chain, processing and deployment date. Do not assume every enterprise assistant has the same regulatory classification. Obtain qualified privacy/legal review.

## Go-live exit criteria
Accountable owner; accepted residual risks; verified authorization boundaries; passed security and AI evaluations; privacy/legal assessments where applicable; operational support; cost controls; tested rollback; evidence retention and recovery plan.

## Open decisions
Enterprise risk taxonomy; approved identity patterns; data classification/retention; model approval process; supplier assurance; evidence repository; incident severity model; periodic review cadence; region-specific regulatory interpretation.

## Disclaimer
This is a reference architecture, not a compliance certification or deployed control environment. Confirm product features, licensing, regional availability and tenant configuration before implementation.