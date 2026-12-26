# 03 — Dynamics 365 Project Operations Resource Intelligence
**Reference architecture | v1.0 | 26 December 2026**

## Executive proposition
A governed resource-intelligence capability that helps project and resource managers understand demand, discover qualified people, compare capacity and make explainable staffing decisions. Dynamics 365 Project Operations remains authoritative for project demand, team membership, bookings and task assignments. AI recommends; authorised managers decide and commit.

**Status:** Proposed reference architecture, not a deployed solution. Validate Project Operations Core versus integrated-with-ERP deployment, product version, resource-management mode, API support, licensing and regional constraints.

## Business outcomes
- Shorten resource shortlisting and fulfilment lead time.
- Improve demand-versus-capacity visibility across projects and business units.
- Identify skill gaps, substitute candidates and over-allocation.
- Reduce booking/assignment mismatches.
- Provide explainable recommendations with source freshness and audit history.

## Personas and process
Project manager creates generic demand with role, mandatory skills, proficiency, dates, effort and priority. Resource manager reviews eligible candidates and alternatives. Skill owner maintains taxonomy and evidence policy. HR/data steward owns workforce source quality. Finance controls restricted rate/cost data. Portfolio manager consumes aggregate demand, utilization and bottleneck insight.

## Functional capabilities
1. Demand capture and normalization.
2. Candidate eligibility filtering and skill matching.
3. Current availability and calendar conflict check.
4. Explainable candidate ranking and scenario comparison.
5. Human review, approval and booking.
6. Booking-versus-assignment reconciliation.
7. Portfolio capacity, utilization and skill-gap analytics.
8. Feedback capture with reason codes and model/rule version.

## Microsoft technology map
| Layer | Responsibility |
|---|---|
| Dynamics 365 Project Operations | Project demand, team, requirements, bookings, task assignments |
| Dataverse | Operational data, security, custom recommendation and audit records |
| Power Apps / Project Operations UI | Manager review and exception workbench |
| Copilot Studio | Conversational discovery and explanation where appropriate |
| Azure AI Foundry | Approved model inference/evaluation for language tasks |
| Azure AI Search | Search approved skill evidence; not authoritative for live capacity |
| API Management + Functions | Bounded read/query and booking command facade |
| Service Bus / Event Grid | Durable change events and asynchronous projection updates |
| Entra ID | Workforce and workload identity |
| Power BI / Fabric (optional) | Portfolio analytics |
| Azure Monitor / App Insights / Sentinel | Observability and security operations |

## Important product semantics
Project Operations bookings and task assignments are distinct and may diverge; reconciliation is a required business control. Central and Hybrid resource-management modes change who fulfils and books demand. Do not design around an assumed one-to-one relationship or a single booking workflow.

## Documentation
- [Architecture diagrams and process flows](diagrams/reference-architecture.md)
- [Data model, API and event contracts](design/data-and-integration.md)
- [Security, NFR and operations](design/security-nfr-operations.md)
- [Test strategy and acceptance](assurance/test-strategy.md)
- [Microsoft Learn references](references/microsoft-learn.md)

## Design decisions
- Project Operations remains the system of record.
- AI recommendation never writes a booking.
- Live capacity is checked against the scheduling domain at decision time and rechecked at commit.
- Ranking uses approved job-related factors only; no protected or sensitive attributes or proxies.
- Separate recommendation records from operational commands.
- Use supported Project Operations operations; never directly mutate platform-managed tables.

## Open discovery decisions
Deployment type; Central/Hybrid mode; skills source of truth; HR/calendar integration; country and business-unit boundaries; data access; utilization definitions; cost/rate visibility; booking API support; data retention; model/region; licensing and target SLOs.

## Disclaimer
This is an architect-authored reference design. It does not claim custom APIs, agents, integrations or dashboards have been deployed. Numeric SLOs and cost assumptions require workload evidence and business approval.
