# Enterprise AI Security & Governance Reference Architecture

**Reference architecture | Version 1.0 | December 2026**

## Purpose
A reusable control framework for solutions using Copilot Studio, Azure AI Foundry, Azure AI Search, Power Platform, Dataverse, and Azure integration services. Covers intake, risk assessment, design, build, release, runtime monitoring, and retirement. This is not a legal opinion, certification, or claim of completed compliance.

## Governance operating model

| Role | Accountability |
|---|---|
| Business owner | Outcomes, process ownership, acceptable residual risk |
| Product/service owner | Backlog, service levels, user feedback, lifecycle |
| Solution architect | End-to-end design, integration, NFRs, decisions |
| Data owner/steward | Classification, quality, access, retention, source approval |
| Security architect | Threat model, identity, security assurance |
| Privacy/legal | DPIA and regulatory interpretation where applicable |
| AI risk owner | Use-case risk, oversight, evaluation criteria |
| Platform operations | Environments, monitoring, incidents, release controls |

Name an accountable owner for every use case, data source, agent, model deployment, and production service.

## Core control domains

### Identity and access
- Use Microsoft Entra ID for workforce authentication and appropriate external identity patterns for customer channels.
- Use managed identities for supported workload-to-workload access.
- Separate human, agent runtime, integration workload, and administrator privileges.
- Apply least privilege, privileged access controls, periodic reviews, and emergency access procedures.
- Authorize every business action at the API/data-service boundary; prompts never grant access.

### Data protection and privacy
- Classify prompts, retrieved content, outputs, and telemetry.
- Minimize personal data in prompts/logs; define redaction and retention.
- Apply source permissions during retrieval and revalidate access for downstream actions.
- Document residency, processing, retention, deletion, and data-subject request handling.
- Complete a DPIA or other privacy assessment when required by actual processing and risk.

### Model and agent safety
- Maintain an approved model/capability register: owner, region, version, intended use, limitations, review date.
- Test direct/indirect prompt injection, data leakage, unsafe output, hallucination, tool misuse, and denial-of-service.
- Restrict tools by agent purpose; validate all arguments and outputs.
- Define abstention, escalation, human oversight, and kill-switch behaviour.

### Platform and integration
- Separate development, test, and production with controlled promotion.
- Apply Power Platform DLP and connector governance.
- Protect APIs and event flows with authentication, authorization, schema validation, throttling, replay protection, and dead-letter handling.
- Store secrets in Key Vault and rotate them; prefer managed identity where supported.

### Operations and assurance
- Correlate user/session, agent run, retrieval, model, and tool events using non-sensitive correlation IDs.
- Monitor quality, safety, latency, failures, cost, and business outcomes.
- Establish alert thresholds, on-call ownership, incident playbooks, backup/restore, and recovery objectives.
- Reassess risk after model, prompt, source, tool, or workflow changes.

## AI threat model

| Threat | Example | Mitigations | Evidence |
|---|---|---|---|
| Direct prompt injection | User asks agent to ignore policy | Input handling, tool restrictions, red-team tests | Test results, policy configuration |
| Indirect prompt injection | Malicious instruction in retrieved document | Treat passages as untrusted; source governance; tool gating | Retrieval tests, source review |
| Data exfiltration | Agent reveals another customer's records | ACL-aware retrieval, server authorization, isolation tests | Access tests, audit samples |
| Excessive agency | Tool invoked beyond task need | Narrow contracts, least privilege, human approval | Tool allowlist, permission review |
| Insecure output handling | Generated values passed unsafely to API | Schema and business validation | API tests, code review |
| Service abuse | High request volume exhausts quota | Rate limits, quotas, budgets, anomaly alerts | Load tests, usage dashboards |
| Supply-chain compromise | Untrusted connector, package, model, or source | Supplier process, version controls, security review | Supplier assessments |
| Logging leakage | Sensitive prompts retained in telemetry | Minimization, redaction, access controls, retention | Logging configuration |
| Availability failure | Model/search/connector outage | Timeouts, fallback, circuit breaker, recovery plan | Resilience tests, runbooks |

Use STRIDE for conventional application/integration threats and add AI-specific scenarios. Record owner, likelihood, impact, treatment, residual risk, and acceptance authority.

## Microsoft control mapping

| Platform | Control focus |
|---|---|
| Entra ID | Authentication, conditional access, workload identities, privileged access, reviews |
| Power Platform | Environment strategy, DLP, connector governance, solution ALM |
| Copilot Studio | Publishing governance, channel restrictions, authentication, tool/topic controls |
| Azure AI Foundry | Model access/deployment, evaluation, safety controls, monitoring |
| Azure AI Search | Access configuration, index permissions strategy, filtering, source lifecycle |
| Dataverse/Dynamics 365 | Security roles, row/column security where applicable, auditing, API authorization |
| API Management/Functions | Authentication, authorization, validation, throttling, managed identity, API versioning |
| Key Vault | Secret/key access, rotation, audit, private connectivity where required |
| Monitor/Application Insights/Sentinel | Diagnostics, correlation, alerting, detection, incident workflow |

Exact features depend on SKU, tenant settings, region, and service version; validate before committing to a control design.

## Lifecycle gates
1. Intake: use case, owner, users, outcome, data categories, intended autonomy.
2. Risk classification: privacy, security, safety, regulatory applicability, oversight.
3. Architecture review: context, flows, trust boundaries, identities, integrations, NFRs.
4. Build assurance: secure development, approved sources/models/tools, evaluation datasets.
5. Pre-production: threat model, privacy review, penetration/red-team, isolation, load/failure tests.
6. Release: business, security, privacy, platform, and operations sign-offs.
7. Runtime: KPI, safety, quality, cost, incident, and access review.
8. Change/retirement: reassess material changes; revoke access and manage data/integration retirement.

## Regulatory considerations
Assess applicability based on the actual use case, jurisdiction, role in the AI value chain, processing, and deployment date. Potentially relevant frameworks include GDPR, the EU AI Act, NIS2 or sector-specific obligations, internal policies, and contracts. Do not assume every enterprise assistant has the same regulatory classification. Obtain qualified legal/privacy review for the actual deployment.

## Minimum evidence pack
Use-case registration and accountable owner; data inventory and source approvals; architecture/data-flow/trust-boundary diagrams; identity and permission matrix; threat model and privacy assessment; model/agent register and evaluation results; security, isolation, red-team, resilience and performance tests; release approvals, rollback, runbooks, dashboards, incidents; periodic access, risk, quality, and supplier reviews.

## Go-live exit criteria
Production approval requires an accountable business owner, accepted residual risks, verified authorization boundaries, passed security and AI evaluations, privacy/legal assessments where applicable, operational support, cost controls, tested rollback, and evidence retention. A successful demo alone is not production readiness.
