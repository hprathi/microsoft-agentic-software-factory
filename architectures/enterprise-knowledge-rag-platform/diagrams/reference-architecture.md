# Enterprise Knowledge and RAG — Reference Diagrams

## 1. Logical platform
~~~mermaid
flowchart TB
 subgraph Sources
  SP[SharePoint]
  DV[Dataverse]
  B[Approved Blob / repositories]
 end
 subgraph Ingestion
  CON[Connectors / change capture]
  LAND[Encrypted landing / quarantine]
  PROC[Parse, classify, normalize]
  ACL[Source ID, version, owner, ACL metadata]
  CHUNK[Chunk and enrich]
  EMBED[Embedding generation]
 end
 subgraph Retrieval
  IDX[(Azure AI Search)]
  AUTH[Authenticate caller and derive access scope]
  Q[Hybrid query]
  FILTER[Document permission enforcement]
  RANK[Rank and threshold]
 end
 subgraph Experience
  APP[Copilot / business app]
  ORCH[Grounding orchestrator]
  MODEL[Approved model]
  OUT[Answer + authorized citations]
 end
 SP & DV & B --> CON --> LAND --> PROC --> ACL --> CHUNK --> EMBED --> IDX
 APP --> AUTH --> Q --> IDX --> FILTER --> RANK --> ORCH --> MODEL --> OUT --> APP
 ACL --> RECON[ACL/deletion reconciliation]
 RECON --> IDX
 MON[Azure Monitor / App Insights] <-->|telemetry| Ingestion
 MON <-->|telemetry| Retrieval
~~~

## 2. Query-time sequence
~~~mermaid
sequenceDiagram
 actor User
 participant App
 participant Entra as Entra ID
 participant API as Retrieval API
 participant Search as Azure AI Search
 participant Model as Approved model
 User->>App: Ask question
 App->>Entra: Authenticate
 Entra-->>App: Identity token
 App->>API: Query and identity context
 API->>API: Validate token and derive access scope
 API->>Search: Hybrid query with enforced ACL scope
 Search-->>API: Authorized passages and source IDs
 API->>API: Threshold, deduplicate, validate access
 API->>Model: Minimum authorized context + citations
 Model-->>API: Grounded answer candidate
 API->>API: Validate citations and safety
 API-->>App: Answer or safe abstention
 App-->>User: Render answer and source links
~~~

## 3. Document lifecycle
~~~mermaid
stateDiagram-v2
 [*] --> Discovered
 Discovered --> Quarantined
 Quarantined --> Validated: type, malware, policy pass
 Quarantined --> Rejected: invalid / prohibited
 Validated --> Indexed: parse, ACL, chunk, embed
 Indexed --> Updated: source version or ACL changes
 Updated --> Indexed: reconcile and re-index
 Indexed --> Restricted: access revoked
 Restricted --> Indexed: new approved ACL
 Indexed --> Deleted: source deletion / retention expiry
 Restricted --> Deleted
 Deleted --> [*]
~~~

## 4. Trust boundaries
Source connector: least-privilege read access. Staging: encryption, malware scanning and retention. Index: RBAC, network controls and sensitivity partitioning. Query: validate caller identity and enforce document access before model context. Model: approved endpoint, region and data handling. Experience: citations, safe abstention and minimal telemetry.
