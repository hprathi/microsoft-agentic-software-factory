# Enterprise AI Security & Governance — Reference Diagrams

**Diagram status:** Conceptual control architecture. It does not represent a configured tenant or guarantee that a specific control is enabled.

## 1. Enterprise AI control architecture

```mermaid
flowchart TB
  subgraph Governance[Governance and risk plane]
    REG[AI use-case / agent / model register]
    RISK[Risk classification and threat assessment]
    GATE[Architecture and release gates]
    EVID[Control evidence and risk acceptance]
    REG --> RISK --> GATE --> EVID
  end
  subgraph Identity[Identity and access plane]
    HUMAN[Workforce identity]
    WORK[Workload identity]
    ADMIN[Privileged administrator identity]
    ENTRA[Microsoft Entra ID]
    HUMAN & WORK & ADMIN --> ENTRA
  end
  subgraph Workload[AI workload plane]
    CHANNEL[Channels and business applications]
    AGENT[Copilot Studio / agent orchestration]
    MODEL[Approved model endpoint]
    SEARCH[Knowledge retrieval]
    API[APIM / governed tools]
    DATA[Dataverse and business systems]
    CHANNEL --> AGENT
    AGENT --> MODEL
    AGENT --> SEARCH
    AGENT --> API --> DATA
  end
  subgraph Protection[Protection and operations plane]
    DLP[Power Platform DLP / environment controls]
    KV[Key Vault / secret lifecycle]
    MON[Azure Monitor / App Insights]
    SIEM[Microsoft Sentinel / SOC]
    IR[Incident response and recovery]
    MON --> SIEM --> IR
  end
  ENTRA -. authentication and authorization .-> AGENT
  ENTRA -. workload access .-> API
  DLP -. connector/environment guardrails .-> AGENT
  KV -. secrets where needed .-> API
  AGENT --> MON
  API --> MON
  GATE -. release authorization .-> Workload
  EVID -. assurance evidence .-> GATE
```

## 2. Identity separation and authorization boundaries

```mermaid
flowchart LR
  U[Human user] -->|interactive sign-in| ENTRA[Microsoft Entra ID]
  ENTRA -->|user token / supported delegated flow| APP[Business application or agent channel]
  APP --> ORCH[Agent orchestration]
  ORCH -->|narrowly scoped tool request| APIM[API Management]
  APIM --> SVC[Business service]
  MI[Workload identity] -->|service authentication| SVC
  SVC -->|authorize actor + target + operation| AUTHZ[Business authorization check]
  AUTHZ --> DV[Dataverse / business system]
  AUTHZ --> AUDIT[Audit event]
```

**Important:** this is a conceptual identity separation pattern, not a claim that every Copilot Studio connector supports token pass-through or delegated access in the same way. Select a supported authentication model per channel and tool. If the downstream service uses an application identity, it must not silently expand the initiating user's data permissions.

## 3. AI threat and control lifecycle

```mermaid
flowchart TD
  INTAKE[Use-case intake and owner] --> CLASS[Risk and data classification]
  CLASS --> THREAT[Threat model and privacy screening]
  THREAT --> DESIGN[Architecture and control design]
  DESIGN --> BUILD[Secure configuration and development]
  BUILD --> TEST[Functional, security, red-team and AI evaluation]
  TEST --> DEC{Release criteria met?}
  DEC -->|No| REM[Remediate / accept risk through authority]
  REM --> TEST
  DEC -->|Yes| APPROVE[Business, security, privacy and operations approval]
  APPROVE --> RELEASE[Controlled release]
  RELEASE --> MON[Monitor quality, access, safety, cost and incidents]
  MON --> CHANGE[Material change / periodic review]
  CHANGE --> THREAT
  MON --> RETIRE[Retirement, access revocation and data lifecycle]
```

## 4. Control-to-evidence chain

```mermaid
flowchart LR
  REQ[Requirement / risk] --> CTRL[Control objective]
  CTRL --> DESIGN[Architecture decision]
  DESIGN --> CONFIG[Configuration / implementation]
  CONFIG --> TEST[Test procedure]
  TEST --> RESULT[Result and evidence]
  RESULT --> OWNER[Control owner review]
  OWNER --> ACCEPT[Residual risk acceptance / release gate]
```

## Architecture review questions
- Are human, workload and administrator identities distinct?
- Is authorization enforced at each data and business-action boundary?
- Are secrets kept out of prompts, source code and telemetry?
- Are agent tools explicitly allowlisted and bounded?
- Are prompt injection and indirect injection tested?
- Can access be revoked promptly when a source ACL or user role changes?
- Are audit, incident response, rollback and recovery demonstrated?
- Does every important control have an owner and evidence?
