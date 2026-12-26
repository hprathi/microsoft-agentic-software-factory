# 05 — Enterprise Knowledge and RAG Platform
**Reference architecture | v1.0 | 26 December 2026**

## Executive proposition
A governed enterprise knowledge platform that ingests approved content from multiple repositories, preserves provenance and access rules, and exposes permission-aware retrieval to employees and agents. Azure AI Search is a retrieval service, not the document or permission system of record.

## Capabilities
Source onboarding and ownership; extraction and normalization; classification and metadata; chunking and embeddings; indexing; hybrid retrieval; semantic reranking where justified; document-level authorization; citations; feedback; evaluation; retention, deletion and re-indexing.

## Microsoft technology responsibilities
SharePoint, Dataverse and approved repositories remain sources; Azure Functions/Logic Apps/Data Factory or supported indexers handle ingestion; Azure Storage can stage/quarantine; Azure AI Search provides hybrid/vector retrieval; Azure AI Foundry provides approved model/embedding deployments where appropriate; Copilot Studio or custom orchestrator consumes a secured retrieval API; Entra ID and managed identity provide identity; Monitor/App Insights/Sentinel provide operations.

## Design rules
- Preserve source ID, URI, version, owner, classification, timestamps and permission metadata.
- Choose ACL pattern per source: native supported permission integration, delegated retrieval, or tested security trimming.
- A metadata filter is not authorization unless identity provenance, ACL freshness and bypass resistance are demonstrated.
- Remove/restrict access after ACL change, deletion or retention expiry across index, caches and derived data.
- Treat retrieved content as untrusted input; documents cannot override system policy or grant tool access.
- Model receives only authorized, minimized passages; citations must resolve to authorized source items.

## Documentation
- [Reference architecture and lifecycle diagrams](diagrams/reference-architecture.md)
- [Index schema and API contracts](design/index-and-api-contracts.md)
- [Security, privacy, NFR and operations](design/security-nfr-operations.md)
- [Evaluation and test strategy](assurance/evaluation-and-tests.md)
- [Microsoft Learn references](references/microsoft-learn.md)

## Open decisions
Source inventory/ownership; ACL capability; supported connectors; classification; languages; ingestion frequency; deletion SLA; index SKU/replicas/partitions; region/network; model; retention/legal hold; target SLO and cost.

**Status:** Reference design, not deployed. Verify feature status, API version, source-specific ACL semantics, region and licensing.
