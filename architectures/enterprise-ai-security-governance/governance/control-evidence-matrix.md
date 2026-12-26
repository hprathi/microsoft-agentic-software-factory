# Enterprise AI Security & Governance — Control and Evidence Matrix

| Domain | Control objective | Microsoft control areas to assess | Evidence required | Owner |
|---|---|---|---|---|
| Use-case governance | Every AI use case has owner, purpose, autonomy and risk tier | Power Platform inventory/governance; organisational AI register | Approved use-case record | Business/AI risk owner |
| Workforce identity | Strong, reviewed human access | Entra ID authentication, Conditional Access, access reviews | Policy export, access review | Identity team |
| Workload identity | No shared broad credentials | Managed identities/service principals where supported; workload access | Identity map, role assignments | Platform/security |
| Data access | User sees only permitted records/documents | Dataverse security; source ACL; Search filtering design | Positive/negative access tests | Data owner |
| Tool governance | Agent can call only required operations | Copilot Studio tools/actions; APIM; Function/API authorization | Tool inventory, schema and authorization tests | Solution owner |
| Data protection | Minimise, classify, retain and delete data | Purview/tenant policies where licensed; source retention; Key Vault | Data inventory, retention and deletion evidence | Privacy/data owner |
| AI safety | Test injection, unsafe output and excessive agency | Foundry evaluation/safety capabilities; agent policies | Evaluation and red-team report | AI risk owner |
| Platform governance | Controlled environments/connectors | Power Platform environments, DLP and solution ALM | Environment/DLP exports | Platform owner |
| API security | Validate, throttle and audit commands | API Management, Functions, Entra ID | API test, policy configuration | Integration owner |
| Secrets | Protect and rotate secrets | Key Vault, managed identity | Access policy/RBAC and rotation evidence | Cloud security |
| Observability | Detect failures, abuse, quality/cost drift | Azure Monitor, App Insights, Sentinel | Dashboards, alerts, incident tests | Operations/SOC |
| Secure delivery | Reviewed and reproducible releases | GitHub controls, scanning, approvals, environment promotion | Pipeline evidence, change approvals | Engineering/platform |
| Resilience | Recover from dependency and region failure | Backup/restore, service recovery design | DR exercise, RTO/RPO results | Service owner |
| Regulatory assessment | Determine actual obligations and role | GDPR/EU AI Act and sector rules as applicable | DPIA/legal assessment, applicability record | Privacy/legal |

## Evidence record format
For every control record: control ID, scope, implementation owner, design reference, configuration location, test procedure, expected result, actual result, evidence URI, date, reviewer, exception, residual risk and next review date.

## Governance gates
- Intake: owner, purpose, affected users, data categories and autonomy.
- Design: architecture, data flow, identity, threat model and privacy screening.
- Build: approved models, sources, tools, secure SDLC and evaluation.
- Pre-production: penetration/red-team, isolation, performance, resilience and privacy evidence.
- Release: accountable sign-offs and rollback readiness.
- Runtime: KPI, safety, access, cost, incident and drift review.
- Change/retirement: reassess material changes; revoke access and manage data deletion.

Product feature availability and licensing vary. Confirm current tenant configuration and service documentation before treating a control as implemented.
