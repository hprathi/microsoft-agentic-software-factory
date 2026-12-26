# Security, Privacy, NFRs and Operations — Knowledge Platform

## Threat controls
| Threat | Control |
|---|---|
| ACL spoofing | Resolve permission metadata from trusted source |
| Stale ACL | Event updates plus periodic reconciliation; fail closed for sensitive content |
| Prompt injection in documents | Treat retrieved content as data, not instructions |
| Cross-tenant leakage | Tenant partition or physical isolation; negative tests |
| Data exfiltration | Classification, approved endpoint/region, output policy |
| Poisoned source | Owner approval, provenance, malware/content validation |
| Citation spoofing | Server-issued source IDs and citation validation |
| Cost abuse | Query quotas, token limits, ingestion budget and alerts |

## Privacy lifecycle
Document source, purpose, owner, classification, retention, region and deletion obligations. Apply lifecycle to source, landing, index, caches, embeddings, backups and telemetry. A deletion is not complete until derived content is removed or inaccessible under policy. Record residual backup retention.

## NFR starting targets (validate)
| Measure | Initial target |
|---|---|
| Retrieval API latency | p95 ≤ 3 seconds excluding generation |
| Recall@10 | ≥ 0.85 on approved benchmark |
| Grounded answer rate | ≥ 95% for in-scope answerable test set |
| Citation correctness | ≥ 98% citations support claim and resolve for caller |
| ACL leakage | Zero unauthorized chunks in security corpus |
| High-risk ACL revocation | Within 5 minutes, subject to source event capability |
| Ingestion freshness | 95% normal changes indexed within 15 minutes |
| Custom layer recovery | Proposed RTO 4h / RPO 1h |

## Evaluation and observability
Evaluate retrieval separately from generation: Recall@k, nDCG/MRR, precision, groundedness, relevance, citation accuracy, abstention, harmful output and unauthorized retrieval. Dashboards: ingestion lag, connector failures, ACL reconciliation lag, index errors, query latency, empty-result rate, retrieval score, citation failures, token consumption and cost per answer.

Runbooks: source outage, ACL drift, mass deletion, index corruption, model outage, prompt injection incident, quota exhaustion and region degradation. If ACL metadata is stale beyond policy, fail closed. Keep source repositories authoritative and maintain a rebuild path.
