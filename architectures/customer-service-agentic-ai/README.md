# Enterprise Customer Service Agentic AI Platform

**Reference architecture | Version 1.0 | December 2026**

## Executive intent
A governed set of specialist agents assists service representatives with triage, case summarization, knowledge retrieval, response drafting, and approved CRM operations. Human representatives retain control of consequential decisions.

**Outcomes to baseline:** average handling time, first-contact resolution, manual triage effort, knowledge reuse, response consistency, and customer experience. Benefits remain hypotheses until measured in a pilot.

## Scope
In scope: Dynamics 365 Customer Service case context, authenticated agent experience, intent and urgency classification, knowledge retrieval, case summarization, response drafting, controlled CRM actions, escalation, and telemetry.

Out of scope: autonomous refunds or financial commitments, unsupervised entitlement changes, replacement of the CRM system of record, and unrestricted agent/tool access.

## Logical architecture

| Layer | Components | Responsibility |
|---|---|---|
| Experience | Dynamics 365 Customer Service workspace; optional authenticated self-service | Agent/customer interaction |
| Orchestration | Copilot Studio agent and specialist hand-offs | Route tasks, manage bounded context, request approval |
| Reasoning | Azure AI Foundry model deployments | Classification, synthesis, drafting |
| Knowledge | Azure AI Search; approved SharePoint/document sources; ingestion pipeline | Permission-aware retrieval and source references |
| Business services | Dataverse; Dynamics 365 APIs; API Management; Azure Functions | Validated reads and business actions |
| Identity/secrets | Microsoft Entra ID; managed identities; Key Vault | Authentication, authorization, secret protection |
| Governance/operations | Power Platform environments and DLP; Azure Monitor/Application Insights | Policy, telemetry, release, operations |

Validate supported integration patterns and product capabilities for the exact tenant and licensing; do not assume every component can call every other component directly.

## Agent capability contracts

| Capability | Input | Output | Guardrail |
|---|---|---|---|
| Triage | Message and permitted case context | Intent, urgency, suggested queue | Human override; do not infer protected traits |
| Case summarizer | Authorized case timeline | Structured summary and record references | Cite source records; omit inaccessible fields |
| Knowledge specialist | Question, caller context, retrieval filters | Answer, citations, confidence signal | ACL-aware retrieval; abstain when evidence is weak |
| Response drafter | Case context, approved knowledge, policy | Draft response | Representative approves before sending |
| CRM action specialist | Explicit request and validated parameters | Proposed/completed approved action | Allowlist, server-side authorization, idempotency |

Each contract should specify purpose, inputs/outputs, classification, tools, authorization context, timeout, retry, error model, version, and evaluation criteria. Agents must not inherit broad Dataverse privileges for convenience.

## Main interaction flow
1. Representative opens a case in Dynamics 365 Customer Service.
2. Experience supplies only the user and case context required for the task.
3. Orchestration selects a specialist capability; hand-offs carry a correlation ID and bounded task payload.
4. Knowledge retrieval applies the caller's authorized scope and returns source identifiers.
5. Model generates a structured recommendation grounded in retrieved evidence and permitted CRM context.
6. Policy checks validate requested action, parameters, confidence, and approval requirement.
7. Representative reviews the summary/draft. For CRM writes, the business service rechecks identity, record access, validation rules, and idempotency.
8. Platform records decisions, tool outcomes, source references, and telemetry while minimizing sensitive content.

## Trust boundaries and security
- Treat customer messages, uploaded files, retrieved passages, and tool outputs as untrusted input.
- Separate channel, authenticated experience, orchestration, model, retrieval/index, and business-action boundaries.
- Enforce authorization at business API and Dataverse layers; prompts are not authorization controls.
- Use Entra ID and managed identities where supported; never embed credentials in prompts or flows.
- Apply environment-specific Power Platform DLP and restrict connectors to approved purposes.
- Validate tool arguments server-side; use allowlists and least-privilege service identities.
- Test prompt injection, data exfiltration, cross-customer retrieval, unsafe output, replay, and excessive tool invocation.

## Knowledge/RAG lifecycle
1. Register sources, owners, classification, retention, and permitted audiences.
2. Extract and normalize content while preserving source ID, version, timestamp, and access metadata.
3. Chunk and enrich using a documented strategy.
4. Generate embeddings and index in Azure AI Search using approved configurations.
5. Enforce access filtering at query time and test cross-user isolation.
6. Reconcile source changes/deletions and define re-indexing and stale-content SLAs.
7. Evaluate retrieval quality, groundedness, citation correctness, and access isolation before release and after material changes.

## Non-functional requirements to baseline

| Area | Measures to define |
|---|---|
| Performance | p50/p95 by journey; retrieval and tool-call budgets |
| Availability | Service SLO; dependency failure behaviour; graceful degradation |
| Scale | Concurrent sessions, peak arrival rate, index size, token throughput |
| Resilience | Timeout, bounded retry/backoff, circuit breaker, idempotent writes |
| Security | Zero unauthorized record/document access in negative tests |
| Privacy | Data minimization, retention, redaction, subject-rights process |
| Quality | Task success, groundedness, citation accuracy, escalation/abstention |
| Cost | Cost per assisted/resolved case; model/search consumption; budget alerts |

Numeric thresholds require workload discovery, baseline measurement, and capacity testing.

## Exception journeys
- No reliable knowledge: state evidence is insufficient and route to a human.
- Conflicting sources: disclose conflict and follow source-governance hierarchy.
- Model/search unavailable: preserve CRM access and provide a non-AI fallback.
- CRM write rejected: show a safe error and avoid blind retries.
- Authorization denied: stop; never retry with a more privileged identity.
- Prompt injection suspected: treat content as data, block prohibited tool paths, and escalate.
- Low confidence or sensitive intent: require human review.

## Delivery and acceptance
Work packages: discovery/KPI baseline; platform foundation; source onboarding and ACL design; agent contracts/orchestration; CRM integration and authorization; threat/privacy/quality/load assurance; controlled pilot; staged scale-up with support ownership and runbooks.

Acceptance requires no unauthorized disclosure in the agreed test suite; authenticated, authorized, validated, auditable and idempotent writes; enforced human approval for consequential actions; agreed retrieval/response evaluation thresholds; tested fallbacks; and approved monitoring, support, rollback, and incident procedures.

## Discovery decisions
Channels/authentication; authoritative knowledge sources; authorization source for document retrieval; read/draft/approval/automation boundaries for CRM actions; approved model/region/quotas; numeric SLOs, quality thresholds, retention, and cost ceiling. These tenant-specific answers must be resolved during discovery.
