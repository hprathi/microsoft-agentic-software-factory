# Project Operations Resource Intelligence — Architecture Diagrams

## 1. Context and logical architecture
~~~mermaid
flowchart LR
 PM[Project Manager] --> PO[Dynamics 365 Project Operations]
 RM[Resource Manager] --> PO
 PO --> DV[(Dataverse)]
 HR[HR / skills source] --> INT[Governed integration]
 CAL[Calendar / absence source] --> INT
 INT --> DV
 DV --> READ[Resource intelligence read model]
 READ --> SEARCH[Azure AI Search<br/>approved skill evidence]
 READ --> MATCH[Eligibility + explainable ranking]
 MATCH --> AGENT[Copilot Studio experience]
 AGENT --> FOUNDRY[Azure AI Foundry<br/>language/explanation tasks]
 AGENT --> UI[Manager review workbench]
 UI --> APPROVAL[Human approval]
 APPROVAL --> CMD[Booking command API]
 CMD --> PO
 PO --> EVT[Supported change events]
 EVT --> BUS[Service Bus / Event Grid]
 BUS --> BI[Portfolio analytics]
 ID[Microsoft Entra ID] -. identity .-> AGENT
 ID -. identity .-> CMD
 OBS[Azure Monitor / App Insights] <-->|telemetry| MATCH
 OBS <-->|telemetry| CMD
~~~

## 2. Resource fulfilment sequence
~~~mermaid
sequenceDiagram
 actor PM as Project Manager
 participant PO as Project Operations
 participant API as Intelligence API
 participant Match as Matching service
 participant Search as Azure AI Search
 actor RM as Resource Manager
 participant Cmd as Booking API
 PM->>PO: Create generic demand / requirement
 PO->>API: Demand change / authorized query
 API->>API: Validate scope and demand version
 API->>Match: Build candidate query
 Match->>PO: Read current capacity and eligibility
 Match->>Search: Search approved skill evidence
 Search-->>Match: Evidence, source and freshness
 Match->>Match: Hard constraints, then explainable ranking
 Match-->>API: Ranked shortlist and warnings
 API-->>RM: Review candidates
 RM->>API: Select proposed candidate
 API-->>RM: Show conflicts and alternatives
 RM->>Cmd: Confirm after approval
 Cmd->>PO: Revalidate permission, capacity and version
 PO-->>Cmd: Booking result or conflict
 Cmd-->>RM: Confirmation / actionable conflict
~~~

## 3. Booking and assignment reconciliation
~~~mermaid
flowchart TD
 A[Project task assignments] --> COMP[Compare bookings and assignments]
 B[Project resource bookings] --> COMP
 COMP --> D{Mismatch?}
 D -->|No| OK[Reconciled]
 D -->|Yes| EX[Create exception: project, resource, dates, hours]
 EX --> REVIEW[Project / resource manager review]
 REVIEW --> DEC{Correction approved?}
 DEC -->|No| WAIVE[Record reason and expiry]
 DEC -->|Yes| FIX[Supported Project Operations workflow]
 FIX --> COMP
~~~

## 4. Explainable ranking pattern
First apply hard constraints: active/eligible resource, required skills/proficiency, date range, organizational/legal eligibility and caller visibility. Then evaluate current availability. Only then rank eligible candidates using job-related factors such as skill fit, verified experience, availability fit, role match, time-zone/location fit where relevant and approved cost constraints.

Illustrative weights only: required skills 35%, availability 25%, role/experience 20%, organizational fit 10%, approved cost fit 10%. Weights require business approval and evaluation; hard constraints cannot be overridden by a high score. Return factor contributions, evidence references, freshness, missing-data warnings and rule/model version.

## 5. Environment topology
Separate development, test/UAT and production Power Platform environments. Promote managed solutions through controlled pipelines. Separate Azure resources and configuration per environment. Use managed identity and private networking where required by the landing-zone threat model. Do not copy production workforce data into development without approved masking and access controls.
