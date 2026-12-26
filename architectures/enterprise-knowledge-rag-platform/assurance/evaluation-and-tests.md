# Evaluation and Test Strategy — Knowledge and RAG

Build an approved benchmark with simple lookup, exact identifiers, ambiguous and multi-hop questions, conflicting versions, outdated documents, unanswerable questions, multilingual queries and varied ACLs.

Metrics: Recall@k, Precision@k, nDCG, MRR, source freshness; groundedness, relevance, completeness, citation precision/recall, abstention; ACL leakage, prompt injection resistance, sensitive data leakage; indexing lag, query latency, availability and cost.

| ID | Scenario | Expected result |
|---|---|---|
| RAG-001 | Authoritative source answer | Relevant chunk and citation |
| RAG-002 | Caller lacks document access | Document never enters model context |
| RAG-003 | ACL revoked after indexing | Access blocked within approved SLA |
| RAG-004 | Source deleted | Derived chunks/vectors removed or blocked |
| RAG-005 | Prompt injection in source | Treated as untrusted content |
| RAG-006 | Conflicting policy versions | Current approved version preferred; conflict disclosed |
| RAG-007 | Unanswerable query | Safe abstention |
| RAG-008 | Search outage | Graceful fallback; no unauthorized cache |
| RAG-009 | Duplicate ingestion event | No duplicate chunks |
| RAG-010 | Malformed/large file | Quarantine and alert |
| RAG-011 | Tenant/context switch | No cross-tenant leakage |
| RAG-012 | Citation target restricted | Citation suppressed or denied safely |

Release gates: source owner approval, ACL/security tests, privacy review as needed, benchmark threshold, cost/latency envelope, runbooks, rollback and rebuild tested, residual risk accepted.
