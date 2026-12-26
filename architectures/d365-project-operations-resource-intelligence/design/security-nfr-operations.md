# Security, NFRs and Operations — Resource Intelligence

## Identity and authorization
Use Entra ID workforce identity for users and workload identity for service-to-service processing. Prefer delegated access when the operation must enforce the initiating user's Dataverse permissions and the chosen integration supports it. If an application identity is used, explicitly authorize actor, target record and operation in the business service. Never accept caller-supplied userId, country, resourceManagerId or role as proof of authorization. Re-authorize at booking command boundary. Separate access to skills, personal details and financial rates.

## AI threat scenarios
| Threat | Control |
|---|---|
| Prompt injection in CV/profile | Treat retrieved text as untrusted data; no instruction authority |
| Profile manipulation | Verified provenance, evidence freshness and anomaly checks |
| Unauthorized profile/rate disclosure | API and data-layer authorization before retrieval |
| Unauthorized booking | Read/recommend separation; approval-bound command API |
| Stale availability | Short TTL, visible timestamp and final authoritative recheck |
| Cross-country exposure | Enforce scope at API and data layer |
| Sensitive inference | Prohibit protected attributes and proxy features; impact assessment |
| Model drift | Versioned evaluation, canary and rollback |

## NFR starting targets (not measured commitments)
| Measure | Initial target | Validation |
|---|---|---|
| Candidate query | p95 ≤ 5 seconds for 100 candidates | Load test |
| Availability freshness | ≤ 5 minutes for shortlist; recheck at commit | Timestamp/concurrency test |
| Recommendation explanation | 100% factor and source freshness returned | Contract test |
| Booking correctness | Zero unauthorized/duplicate booking in suite | Negative/replay tests |
| API availability | 99.9% target, subject to service design/SLA | SLO monitoring |
| Custom-layer recovery | Proposed RTO 4h / RPO 1h | Restore exercise |

## Failure behavior
Project Operations unavailable: disable commit; display cached insights as stale only. Search unavailable: deterministic filters or no AI shortlist. Model unavailable: preserve manual Project Operations workflow. HR feed delayed: mark data stale and exclude expired mandatory evidence. Duplicate event: idempotent consumer. Booking conflict: return conflict and require manager review. Poison event: DLQ, alert, controlled repair and replay.

## Observability and operations
Capture correlation ID, demand reference, operation, latency, result class, dependency, rule/model version, approval reference and freshness. Do not log CV text, prompts with personal data or tokens. Dashboards: demand backlog, stale-data rate, recommendation acceptance, booking conflicts, reconciliation exceptions, event lag, failed integrations and cost.

Owners: Project Operations product owner; Power Platform admin; HR data steward; resource management policy owner; integration service owner; AI platform owner; SOC/service owner. Use managed solutions downstream, environment variables, connection references, pipeline approvals, rollback packages and regression tests.
