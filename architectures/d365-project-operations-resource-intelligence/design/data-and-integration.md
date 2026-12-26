# Data Model and Integration Contracts — Resource Intelligence

## Source-of-truth matrix
| Domain | Authority | Intelligence projection |
|---|---|---|
| Project, task, team, demand | Project Operations | Read-optimized demand snapshot |
| Resource and bookings | Project Operations / scheduling components | Short-lived availability cache, never final authority |
| Skills/proficiency | Approved HR or governed skills repository | Minimal verified skill evidence |
| Calendar/absence | Approved HR/calendar source | Availability constraints |
| Rates/cost | Finance/Project Operations | Restricted cost projection |
| Recommendations and decisions | Custom Dataverse tables | Audit/reporting |

## Conceptual entities (logical model, not claims about standard table names)
| Entity | Key attributes | Relationship |
|---|---|---|
| ResourceProfileProjection | ResourceId, org unit, role, status, source version, refreshedAt | 1:N skill evidence |
| ResourceSkillEvidence | ResourceId, SkillId, proficiency, evidence type, valid dates, verifier, source ref | N:1 profile |
| SkillTaxonomy | SkillId, category, version, owner, mandatory flag | 1:N evidence |
| ResourceDemandSnapshot | RequirementId, project, role, dates, effort, priority, version | 1:N recommendations |
| CandidateRecommendation | Demand version, candidate, score, factors, expiry, model/rule version | N:1 demand |
| RecommendationDecision | Reviewer, outcome, reason code, timestamp | N:1 recommendation |
| ApprovalRequest | Proposed action, requester, approver, state, expiry | N:1 decision |
| ReconciliationException | Project, resource, period, booking hours, assignment hours, delta, owner | Operational |

## Candidate query contract
POST /v1/resource-demands/{demandId}/candidates/query

Request: top, optional approved filters, asOf. Caller identity and scope are derived from validated token, not a caller-supplied user ID.

Response fields: demandId, demandVersion, evaluatedAt, candidate resource reference, eligibility, score, scoreModelVersion, factor list, evidence references, warnings and profile freshness. Do not return attributes the caller is not authorized to see.

## Booking command contract
POST /v1/resource-bookings

Required: demandId, resourceId, demandVersion, proposedStart, proposedEnd, allocationMethod, approvalReference, idempotencyKey, correlationId.

Before commit: authenticate and authorize actor and target; validate approval is current and bound to this exact action; re-read availability and demand version; validate supported allocation method and business rules; call supported Project Operations operation; record actor, approver, result and correlation metadata. Stale demand/capacity returns conflict and requires review. Retries must not create duplicate bookings.

## Event contract
Use a CloudEvents-compatible envelope with id, source, type, subject, time, schema version and minimal data (demandId, version, changeType). Avoid names, CVs and personal data in broad event topics. Consumers retrieve details through secured APIs.

## Integration patterns
- Synchronous read: APIM → intelligence API → supported Project Operations/Dataverse API.
- Command: APIM → command handler → authorization + business validation → Project Operations operation.
- Asynchronous updates: supported change source/outbox → Service Bus/Event Grid → projection updater.
- HR/skills: source connector → schema/data-quality checks → provenance → governed projection.
- Calendar: approved connector/API with explicit freshness and outage behavior.

## Data quality and lifecycle
Every skill evidence item has source, verification date, validity period and owner. Expired evidence is flagged or excluded by policy. On termination or access-scope change, revoke access and remove/tombstone projections under retention rules. Define source ownership and conflict resolution; avoid uncontrolled bidirectional sync.
