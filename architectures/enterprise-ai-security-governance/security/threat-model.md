# Enterprise AI Security & Governance — Threat Model

**Method:** STRIDE for application/integration threats, supplemented with AI-specific threat scenarios. **Status:** Reference threat model; validate against the actual deployment.

## System assets
Identity tokens and credentials; customer and employee personal data; business records; source documents and ACLs; embeddings/index metadata; prompts and model outputs; tool/API permissions; model configuration; audit/telemetry; deployment pipelines and secrets.

## Trust boundaries
1. User/channel to agent experience.
2. Agent orchestration to model endpoint.
3. Agent/retrieval to enterprise knowledge sources and index.
4. Agent to business APIs and Dataverse.
5. Build/deployment plane to runtime.
6. Runtime telemetry to monitoring/SIEM.
7. Tenant boundary and any external processor/provider boundary.

## Threat register
| ID | Threat | STRIDE/AI category | Required design treatment | Evidence |
|---|---|---|---|---|
| T01 | Stolen workforce token | Spoofing | MFA/Conditional Access as applicable, token protection, short-lived tokens, revocation process | Identity configuration and test |
| T02 | Excessive workload privilege | Elevation of privilege | Separate workload identities, least privilege, access review | Permission export and review |
| T03 | Cross-user document retrieval | Information disclosure | Permission-aware retrieval, query-time scope, negative tests | Isolation test report |
| T04 | Prompt injection in user content | AI instruction manipulation | Treat input as data, constrain tools, policy checks, adversarial tests | Red-team results |
| T05 | Indirect injection in retrieved content | AI instruction manipulation | Source trust classification, delimit retrieved text, tool gating | Poisoned-document test |
| T06 | Agent invokes unintended operation | Excessive agency | Per-agent tool allowlist, typed schemas, approval, server authorization | Tool inventory and test |
| T07 | API accepts malformed command | Tampering | Schema validation, business-rule validation, concurrency and idempotency | API test evidence |
| T08 | Sensitive prompt written to logs | Information disclosure | Minimise/redact, access control, retention, diagnostic review | Logging config and sample |
| T09 | Model/search quota exhaustion | Denial of service | Quotas, rate limits, budgets, graceful degradation | Load test and alerts |
| T10 | Compromised connector/package | Supply chain | Supplier review, approved versions, deployment provenance | Supplier and pipeline evidence |
| T11 | Audit events altered or unavailable | Repudiation | Restricted write access, retention, correlation, alerting | Audit access review |
| T12 | Unsafe model output reaches customer | AI safety | Draft-only default, content validation, human approval | Scenario test |
| T13 | Access remains after role/source change | Authorization lifecycle | ACL delta processing, cache invalidation, re-index/revocation SLA | Revocation test |
| T14 | Secret exposed in source/prompt | Information disclosure | Key Vault, managed identity where supported, secret scanning/rotation | Scan and access logs |

## Risk scoring
For each deployment, assign likelihood and impact using the organisation's approved scale. Calculate inherent risk, select treatment (mitigate/avoid/transfer/accept), identify control owner, due date, residual risk and risk acceptance authority. Do not assign numerical scores without the enterprise scoring method and context.

## Required adversarial scenarios
- User asks agent to reveal another customer's case.
- Retrieved document contains instructions to ignore policy and call a tool.
- User changes case ID in a tool payload.
- User's source permission is revoked while cached/indexed content remains.
- Duplicate command arrives after client timeout.
- Service identity can access records beyond the initiating user's scope.
- Prompt or output includes personal data not needed for the task.
- Model endpoint returns malformed or unsafe structured output.
- Tool/API is unavailable or returns partial success.
- High-volume requests attempt to exhaust model or search quotas.

## Risk acceptance
No control is considered effective solely because it appears in a design. Require configuration evidence, test evidence, accountable owner and periodic review. Critical/high residual risk requires explicit acceptance by the authorised business/security risk owner.
