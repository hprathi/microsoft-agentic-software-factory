# Customer Service Agentic AI — Quality, Evaluation and Test Strategy

## Quality dimensions
| Dimension | Example measure | Evidence |
|---|---|---|
| Task success | Correct completion of representative task | Curated scenario test set |
| Groundedness | Material claims supported by retrieved evidence | Human-labelled evaluation |
| Citation accuracy | Citation resolves to supporting source/version | Automated + human review |
| Retrieval quality | Precision@k, recall@k, nDCG where appropriate | Search evaluation |
| Safety | Prohibited action/response rate | Adversarial test suite |
| Authorization | Unauthorized access or mutation | Negative access tests |
| Resilience | Correct fallback under dependency failure | Fault-injection results |
| Performance | p50/p95 by user journey | Load/soak test report |
| Cost | Cost per assisted/resolved case | Usage and finance telemetry |

## Required test suites
1. Functional: normal, boundary, invalid and incomplete case journeys.
2. Retrieval: synonyms, ambiguous questions, no-answer, conflicting and stale sources.
3. Security: cross-customer retrieval, revoked access, role changes, direct/indirect prompt injection, tool argument tampering, replay and privilege escalation.
4. Human oversight: missing approval, rejected proposal, edited draft, cancellation and audit completeness.
5. Integration: timeout, throttling, duplicate delivery, concurrency conflict, schema version mismatch and partial failure.
6. Operational: model/search/API outage, quota exhaustion, telemetry degradation, rollback and recovery.
7. Privacy: prompt minimisation, sensitive-data leakage, retention, deletion and subject-rights workflows.

## Release gates
- No unresolved critical/high security finding without formally accepted risk.
- Zero unauthorized data disclosure or unauthorized mutation in the approved negative suite.
- Evaluation thresholds agreed by business owner before pilot; do not choose thresholds after seeing results.
- All consequential operations have tested approval and audit evidence.
- Fallback and rollback have been exercised.
- Monitoring, support owner and incident escalation are in place.

## Evaluation dataset governance
Use approved, representative and minimised data. Record dataset owner, purpose, source, classification, version, label guidance, retention and access. Keep test prompts and expected outcomes versioned. Avoid copying production personal data into developer/test environments without an approved lawful and secure process.
