# Customer Service Agentic AI — Solution Architecture

**Status:** Reference design v1.1 • **Audience:** Enterprise, solution, security, data and platform architects

## 1. Decision summary
Use Dynamics 365 Customer Service as the system of record and representative workspace. Use Copilot Studio for governed conversational orchestration and approved agent experiences. Use Azure AI Foundry for model-backed reasoning/evaluation where a separately managed model endpoint is justified. Use Azure AI Search for indexed enterprise knowledge. Keep all customer-record mutations behind narrowly scoped business operations that re-authorize the caller and validate business rules.

This is a logical reference design. Exact product connectivity, supported authentication modes, regional availability, quotas and licensing must be verified against the target tenant before implementation.

## 2. Business capability map
| Capability | Primary user | Outcome | Control |
|---|---|---|---|
| Case triage | Service representative | Faster routing and prioritisation | Human override; queue rules remain authoritative |
| Case summarisation | Service representative | Reduced reading effort | Source-linked facts; redact unnecessary personal data |
| Knowledge assistance | Representative | Faster grounded answers | Permission-aware retrieval; citations; abstention |
| Response drafting | Representative | More consistent responses | Draft only; representative sends |
| CRM action proposal | Representative | Less repetitive navigation | Explicit confirmation; server-side authorization |
| Quality insight | Service manager | Better coaching and trend visibility | Aggregated/minimised analytics |

No autonomous refunds, financial commitments, entitlement changes, case closure or customer communication are enabled by default.

## 3. Logical component responsibilities
| Component | Responsibility | Must not become |
|---|---|---|
| Dynamics 365 Customer Service | Case, customer, entitlement and interaction system of record | An AI policy engine |
| Copilot Studio | Conversation, topic/agent orchestration and hand-off | A substitute for API authorization |
| Azure AI Foundry | Approved model deployments, evaluation and model lifecycle | A source of business truth |
| Azure AI Search | Retrieval over approved indexed content | An authorization bypass |
| Dataverse | Business data, security model and auditing | A general-purpose prompt store |
| API Management | API ingress, policy, throttling and version boundary | Sole business authorization layer |
| Azure Functions/business services | Validate and execute bounded operations | An unrestricted generic tool proxy |
| Entra ID | Workforce identity and supported workload identity | Shared credentials |
| Key Vault | Secret/key lifecycle where secrets are required | A store for secrets in prompts |
| Monitor/Application Insights/Sentinel | Telemetry, alerting and security operations | A repository for unrestricted raw prompts |

## 4. Functional journeys
### 4.1 Triage
1. Representative opens a case and invokes assistance.
2. Experience supplies case identifier and minimum task context.
3. Service retrieves permitted case fields under the representative's effective authorization.
4. Classification returns intent, urgency suggestion, rationale and confidence.
5. Existing routing rules and representative judgement determine the final queue/priority.
6. Record suggested and actual outcomes for quality measurement.

### 4.2 Knowledge answer
1. Establish authenticated user and permitted business context.
2. Search approved sources using user/tenant/record scope filters.
3. Return passages with source IDs, version and citation metadata.
4. Assess relevance and evidence sufficiency.
5. Generate a concise answer with citations; abstain or escalate when evidence is weak or conflicting.
6. Log retrieval identifiers and quality signals without unnecessary sensitive text.

### 4.3 Draft response
1. Retrieve case context and relevant knowledge.
2. Generate a draft constrained by approved policy and communication style.
3. Run content and policy checks.
4. Display draft and citations to representative.
5. Representative edits and explicitly sends through the normal CRM channel.
6. Capture feedback and outcome metrics.

### 4.4 Controlled CRM action
1. Agent proposes a named operation and typed parameters.
2. User confirms the action in the trusted experience.
3. Business API authenticates caller/workload and checks record-level authorization.
4. Validate schema, business state, concurrency token and idempotency key.
5. Execute transaction and return a minimal result.
6. Audit actor, operation, target, decision and correlation ID.

## 5. Agent capability contracts
| Agent | Input | Output | Tools | Failure behaviour |
|---|---|---|---|---|
| Triage | Case text + permitted metadata | Intent, urgency, rationale | Read-only case context | Return unclassified; human queue |
| Summariser | Authorized timeline | Structured summary + record refs | Read-only case service | Show source timeline |
| Knowledge | Question + authorization scope | Answer + citations + confidence | Search endpoint | Abstain and route to knowledge owner |
| Drafter | Case + approved knowledge | Draft + source refs | Read-only context/search | No draft; representative writes manually |
| Action proposer | User request + explicit target | Typed proposal | Allowlisted business API | Reject safely; no privilege escalation |

Each contract must additionally define schema/version, data classification, maximum payload, timeout, retry policy, rate limit, authorization mode, audit fields, evaluation set and owner.

## 6. Data model and ownership
| Entity/data set | System of record | Minimum attributes | Classification/handling |
|---|---|---|---|
| Case | Dataverse/D365 | Case ID, status, subject, priority, owner, customer reference | Customer confidential; role/record security |
| Contact/account | Dataverse/D365 | Stable ID, approved contact fields | Personal data; field minimisation |
| Case interaction | D365 or approved channel store | Interaction ID, timestamp, channel, transcript reference | High sensitivity; retention policy |
| Knowledge source | SharePoint/approved repository | Source ID, owner, version, ACL, classification, modified time | Inherit source governance |
| Search chunk | Azure AI Search | Chunk ID, source ID/version, content, ACL metadata | Derived copy; deletion/re-index lifecycle |
| Agent run metadata | Approved telemetry store | Correlation ID, agent/version, timestamps, outcome | Minimise personal data; retention/access controls |
| Action audit | Dataverse or approved audit store | Actor, operation, target, decision, timestamp, correlation ID | Tamper-resistant access and retention |

Do not create a second customer master. Define authoritative ownership and retention for every replicated or derived data set.

## 7. Retrieval and knowledge lifecycle
- Register source owner, classification, permitted audience, retention and deletion authority.
- Extract content using approved connectors/pipeline; preserve source ID, version, modified time and access metadata.
- Normalize, de-duplicate and chunk; document chunking strategy and overlap.
- Generate embeddings using an approved model/region and record model/version.
- Index in Azure AI Search with a documented security-filter design.
- Enforce authorization at query time and revalidate downstream access where required.
- Process source updates/deletions and ACL changes; define measurable freshness and deletion SLAs.
- Evaluate recall@k, precision@k, citation correctness, groundedness and cross-user isolation.
- Rebuild/re-index after material schema, embedding or permission-model changes.

A filter field in an index is not proof of authorization. Demonstrate isolation with adversarial tests for users, groups, tenants and changed permissions.

## 8. Security and identity model
Separate human identity, Copilot/agent runtime identity, integration workload identity and administrator identity. Use delegated user context where the supported product path permits it and where per-user authorization is required. Use managed identity for service-to-service access where supported. If a service identity is used, explicitly document the authorization boundary and prevent it from silently broadening the human user's access.

At every business write boundary: authenticate, authorize the target record, validate business rules, enforce idempotency and emit audit evidence. Prompts and model instructions are not security controls.

## 9. Integration contracts
| Interface | Pattern | Contract requirements |
|---|---|---|
| Agent → case context | API/action | OpenAPI/schema, delegated/service identity, paging, field allowlist |
| Agent → knowledge | Search API | Query scope, filters, source refs, timeout, abstention metadata |
| Agent → CRM write | Business command API | Explicit operation, typed parameters, authorization, idempotency |
| Source → ingestion | Connector/event/batch | Source watermark, ACL delta, deletion tombstone, replay |
| Platform → telemetry | Diagnostic events | Correlation ID, event version, redaction, retention |

Use versioned schemas, bounded retries with jitter, timeouts, circuit breakers, dead-letter/replay for asynchronous work, and idempotency for commands. Never retry authorization failures using a more privileged identity.

## 10. NFR and capacity discovery
Do not invent numeric SLOs before workload discovery. Baseline: concurrent representatives, requests/minute, peak burst, average case-context size, document count/size, index refresh frequency, model tokens per journey, API rate limits and regional constraints.

Set measurable targets for p50/p95 journey latency, availability, retrieval freshness, task success, groundedness, citation accuracy, zero unauthorized disclosure, recovery objectives and cost per assisted/resolved case. Validate with load, soak, dependency-failure and quota tests.

## 11. Resilience and exception handling
| Failure | Expected behaviour |
|---|---|
| Model endpoint unavailable | CRM remains usable; non-AI process available |
| Search unavailable | Abstain; do not fabricate; route to human |
| Stale/conflicting sources | Surface conflict and source dates; escalate |
| API timeout after write | Query operation/idempotency status before retry |
| Authorization denied | Stop and explain; no fallback to broad service identity |
| Prompt injection detected/suspected | Treat content as untrusted; block tools; escalate |
| Quota exhausted | Rate-limit and queue where safe; alert operations |
| Telemetry dependency unavailable | Buffer only approved metadata; do not block critical CRM work |

## 12. Delivery and release gates
1. Discovery: process map, data inventory, KPI baseline, owners and autonomy boundary.
2. Foundation: environment strategy, identity, DLP, networking, logging and cost budgets.
3. Knowledge: source approval, ACL design, ingestion, deletion and retrieval evaluation.
4. Agents: capability contracts, orchestration, prompt/tool governance and test data.
5. Business integration: API contracts, authorization, idempotency and audit.
6. Assurance: threat model, DPIA where required, red-team, isolation, performance and resilience.
7. Pilot: limited users/use cases, human oversight, feedback and rollback.
8. Scale: operating model, SLOs, on-call, capacity and periodic control review.

## 13. Go-live acceptance
- Zero unauthorized record/document access in the agreed negative test suite.
- Every write is authenticated, authorized, validated, idempotent and auditable.
- Consequential actions require approved human confirmation.
- Retrieval and generation meet business-approved evaluation thresholds.
- Fallbacks, rollback, incident response and support ownership are tested.
- Privacy, security, legal, platform and business owners sign off applicable controls.
- Licensing, region, quotas and supported integration paths are validated for the target tenant.

## 14. Open design decisions
Resolve during discovery: channels and authentication; authoritative knowledge sources; ACL enforcement pattern; delegated versus service identity per operation; approved model/region; action allowlist; retention and redaction; numeric SLOs; evaluation thresholds; recovery objectives; budget ceiling; product licensing and connector support.
