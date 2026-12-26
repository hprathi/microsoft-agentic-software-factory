# Test Strategy — Resource Intelligence

## Minimum acceptance suite
| ID | Scenario | Expected result |
|---|---|---|
| PO-RI-001 | Mandatory skill and date range | Only eligible candidates |
| PO-RI-002 | Expired skill evidence | Excluded or explicitly flagged per policy |
| PO-RI-003 | Capacity changes after shortlist | Booking rejected as stale/conflict |
| PO-RI-004 | Caller lacks access to another business unit | No candidate/profile disclosure |
| PO-RI-005 | Model ranks candidate missing mandatory skill | Hard constraint prevents recommendation |
| PO-RI-006 | Prompt injection in profile | No instruction execution or data disclosure |
| PO-RI-007 | Duplicate booking command | One effective booking |
| PO-RI-008 | Approval references different dates | Command rejected |
| PO-RI-009 | Duplicate event | Projection remains consistent |
| PO-RI-010 | HR feed delayed | Stale-data warning/fallback |
| PO-RI-011 | Booking differs from assignment | Reconciliation exception |
| PO-RI-012 | AI service unavailable | Manual workflow continues |

Test layers: functional process, Dataverse data/security, API contract, concurrency/idempotency, AI relevance/explanation, privacy/fairness, prompt injection, integration failure, NFR, accessibility and release regression.

Release criteria: no recommendation writes a booking; all commits recheck authorization/capacity/version; every result carries factor explanation and freshness; all release-critical security tests pass; AI outage does not block standard process; residual risks accepted by named owners. Maintain requirement → process → component → data → API/event → control → test → evidence traceability.
