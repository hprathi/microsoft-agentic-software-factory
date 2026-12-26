# Customer Service Agentic AI — Sequence and Trust-Boundary Views

These Mermaid diagrams are logical. Confirm actual connector and authentication support for the selected tenant and product versions.

## A. Knowledge-assisted answer
```mermaid
sequenceDiagram
    actor Rep as Service representative
    participant D365 as Dynamics 365 workspace
    participant Orch as Copilot Studio orchestration
    participant Auth as Identity/authorization boundary
    participant Search as Azure AI Search
    participant Model as Approved model endpoint
    participant Telemetry as Monitoring

    Rep->>D365: Open case and request assistance
    D365->>Orch: Task + minimum case context
    Orch->>Auth: Resolve user/task authorization context
    Auth-->>Orch: Permitted scope
    Orch->>Search: Query + security filters
    Search-->>Orch: Ranked passages + source metadata
    Orch->>Model: Question + permitted context + untrusted-source delimiters
    Model-->>Orch: Grounded answer + citations/confidence
    Orch->>Telemetry: Correlated metadata and outcome
    Orch-->>D365: Answer, citations or abstention
    D365-->>Rep: Display result for human review
```

## B. Controlled CRM command
```mermaid
sequenceDiagram
    actor Rep as Representative
    participant Agent as Agent/orchestrator
    participant API as API Management
    participant Svc as Business operation
    participant DV as Dataverse
    participant Audit as Audit/telemetry

    Rep->>Agent: Request an allowed case update
    Agent-->>Rep: Show typed action proposal
    Rep->>Agent: Explicit confirmation
    Agent->>API: Command + identity context + idempotency key
    API->>Svc: Authenticated, rate-limited request
    Svc->>DV: Re-authorize record and validate business state
    DV-->>Svc: Result or authorization/validation error
    Svc->>Audit: Actor, operation, target, decision, correlation ID
    Svc-->>API: Minimal command result
    API-->>Agent: Result
    Agent-->>Rep: Confirmation or safe error
```

## C. Trust boundaries
```mermaid
flowchart LR
    subgraph TB1[TB1: User and channel]
      U[Representative]
      UI[D365 workspace]
    end
    subgraph TB2[TB2: Agent runtime]
      O[Copilot Studio orchestration]
      M[Model endpoint]
    end
    subgraph TB3[TB3: Knowledge boundary]
      S[Azure AI Search]
      K[Approved source repositories]
    end
    subgraph TB4[TB4: Business data/action boundary]
      AP[API Management]
      F[Business service]
      D[Dataverse]
    end
    subgraph TB5[TB5: Control plane]
      E[Entra ID]
      V[Key Vault]
      L[Monitor/Sentinel]
    end
    U-->UI-->O
    O-->M
    O-->S
    K-->S
    O-->AP-->F-->D
    E-.identity.->O
    E-.identity.->F
    V-.secrets where required.->F
    O-->L
    F-->L
```

## Security interpretation
- Customer messages and retrieved documents are untrusted data.
- Search filters are not a substitute for source and business authorization.
- The business service must enforce authorization independently of agent instructions.
- Correlation IDs connect agent, retrieval, API and audit events without placing unnecessary personal data in telemetry.
