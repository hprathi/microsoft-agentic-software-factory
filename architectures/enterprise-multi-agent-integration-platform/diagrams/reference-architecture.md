# Multi-Agent Integration Platform — Diagrams

## 1. Platform architecture
~~~mermaid
flowchart TB
 subgraph Agents
  A1[Customer Service agent]
  A2[Project Operations agent]
  A3[Knowledge agent]
 end
 subgraph Control
  REG[Azure API Center<br/>catalogue]
  APIM[Azure API Management<br/>API / MCP gateway]
  POL[Identity, policy, quotas, audit]
 end
 subgraph Services
  MCP[MCP tool servers]
  API[Versioned REST APIs]
  FN[Functions / business services]
  SYS[Dataverse / ERP / HR / CRM]
 end
 subgraph Async
  SB[Service Bus queues/topics]
  EG[Event Grid]
  WORK[Workflow consumers]
 end
 A1 & A2 & A3 --> APIM
 REG -. discovery .-> APIM
 APIM --> POL --> MCP
 APIM --> API --> FN --> SYS
 FN --> SB --> WORK
 SYS --> EG --> SB
 MON[Monitor / App Insights / Sentinel] <-->|telemetry| APIM
 MON <-->|telemetry| FN
~~~

## 2. Tool invocation sequence
~~~mermaid
sequenceDiagram
 actor User
 participant Agent
 participant MCP as MCP client/server
 participant APIM
 participant API as Business API
 participant Data as System of record
 User->>Agent: Request approved business action
 Agent->>MCP: Call allowlisted typed tool
 MCP->>APIM: Tool request and supported auth context
 APIM->>APIM: Authenticate, validate and rate limit
 APIM->>API: Typed operation
 API->>API: Authorize actor, target and business rule
 API->>Data: Execute supported transaction
 Data-->>API: Result
 API-->>APIM: Minimal result and correlation
 APIM-->>MCP: Tool result
 MCP-->>Agent: Result
 Agent-->>User: Explain outcome / ask for approval if needed
~~~

## 3. Asynchronous workflow
~~~mermaid
sequenceDiagram
 participant Agent
 participant API as Command API
 participant SB as Service Bus
 participant Worker
 participant ERP as Enterprise system
 participant DLQ
 Agent->>API: Submit command with idempotency key
 API->>API: Validate and authorize
 API->>SB: Publish accepted command
 API-->>Agent: 202 Accepted + operation ID
 SB->>Worker: At-least-once delivery
 Worker->>Worker: Deduplicate and validate version
 Worker->>ERP: Execute operation
 alt Success
  ERP-->>Worker: Result
  Worker->>SB: Complete / publish result event
 else Retryable failure
  Worker->>SB: Retry with backoff
 else Exhausted or poison
  Worker->>DLQ: Dead-letter and alert
 end
~~~

## 4. Saga model
For multi-system workflows, persist workflow ID, state, step outcome and compensation outcome. If a later step fails, execute a defined compensating action only when business policy permits and the original operation is still owned by that workflow. Never claim atomicity across independent APIs.
