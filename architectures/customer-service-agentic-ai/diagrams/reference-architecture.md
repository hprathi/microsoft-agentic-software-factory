# Customer Service Agentic AI — Reference Diagrams

**Diagram status:** Logical reference views, not tenant deployment diagrams. Validate every connector, identity mode, network path, region and product capability before implementation.

## 1. End-to-end solution context

```mermaid
flowchart LR
  C[Customer / service representative] --> D[Dynamics 365 Customer Service]
  D --> CS[Copilot Studio agent experience]
  CS --> ORCH[Agent orchestration and policy]
  ORCH --> F[Approved model endpoint<br/>Azure AI Foundry]
  ORCH --> R[Knowledge retrieval<br/>Azure AI Search]
  R --> SRC[Approved knowledge sources<br/>SharePoint / Dataverse / repositories]
  ORCH --> APIM[API Management]
  APIM --> SVC[Bounded business operations<br/>Azure Functions / APIs]
  SVC --> DV[Dataverse business records]
  ID[Microsoft Entra ID<br/>human + workload identity] -. identity .-> D
  ID -. identity .-> ORCH
  ID -. identity .-> SVC
  KV[Key Vault] -. secrets only where needed .-> SVC
  OBS[Azure Monitor / App Insights / Sentinel] <-->|diagnostics| ORCH
  OBS <-->|diagnostics| SVC
```

## 2. Knowledge ingestion and retrieval lifecycle

```mermaid
flowchart TB
  subgraph Sources[Governed source systems]
    SP[SharePoint]
    DV[Dataverse]
    DOC[Approved document repositories]
  end
  subgraph Ingestion[Ingestion and governance]
    CON[Approved connectors / ingestion pipeline]
    META[Classification, owner, source ID, version, ACL metadata]
    CHUNK[Parse, normalize, de-duplicate, chunk]
    EMBED[Embedding generation]
  end
  subgraph Retrieval[Retrieval plane]
    IDX[Azure AI Search index]
    AUTH[Resolve caller and authorization scope]
    Q[Query with enforced security scope]
    RANK[Rank, filter and return source references]
  end
  SP & DV & DOC --> CON --> META --> CHUNK --> EMBED --> IDX
  USER[Authenticated representative] --> AUTH --> Q --> IDX --> RANK
  RANK --> AGENT[Agent grounds response and cites sources]
  CHANGE[ACL change / source deletion] --> RECON[Reconcile, revoke, delete or re-index]
  RECON --> IDX
```

**Critical design point:** the index is a derived copy. Document permissions, access revocation, source deletion, retention and re-indexing need explicit lifecycle controls. A metadata filter alone is not proof of authorization; test the selected access-control pattern end to end.

## 3. Controlled business action

```mermaid
sequenceDiagram
  actor Rep as Representative
  participant Agent as Copilot Studio agent
  participant APIM as API Management
  participant Op as Business operation
  participant DV as Dataverse
  participant Audit as Audit/monitoring

  Rep->>Agent: Ask for an allowed case update
  Agent-->>Rep: Present typed action proposal
  Rep->>Agent: Confirm action
  Agent->>APIM: Command, identity context, idempotency key
  APIM->>Op: Authenticated and rate-limited request
  Op->>Op: Validate schema and business rules
  Op->>DV: Re-authorize record and apply change
  DV-->>Op: Result / validation error
  Op->>Audit: Actor, operation, target, decision, correlation ID
  Op-->>APIM: Minimal result
  APIM-->>Agent: Result
  Agent-->>Rep: Confirmation / safe error
```

## 4. Environment and deployment view

```mermaid
flowchart TB
  subgraph Dev[Development environment]
    SOL[Power Platform solution]
    SRC[Source control]
    PIPE[Build and validation pipeline]
  end
  subgraph Test[Test / validation environment]
    UAT[Managed solution]
    EVAL[Prompt, retrieval and agent evaluation]
    SEC[Security and integration tests]
  end
  subgraph Prod[Production environment]
    PP[Production Power Platform environment]
    AZ[Approved Azure services]
    MON[Central monitoring and SIEM]
  end
  SRC --> PIPE --> UAT
  SOL --> PIPE
  UAT --> EVAL --> SEC
  SEC -->|approved promotion| PP
  PP <--> AZ
  PP --> MON
  AZ --> MON
```

Environment topology, managed identity, private networking, deployment automation and service boundaries must be selected for the organisation's tenant and landing zone. This diagram intentionally avoids implying a specific network or availability-zone design.

## 5. Design review questions
- Is the caller identity preserved where per-user authorization is required?
- Does every write re-authorize the target record at the business boundary?
- Can a user retrieve content after source permissions have been revoked?
- Are prompts, retrieved documents and tool outputs treated as untrusted?
- Are model, search and API outages handled without blocking core CRM work?
- Can operations correlate a user journey without logging unnecessary personal data?
- Are approval, rollback, recovery and support responsibilities explicit?
