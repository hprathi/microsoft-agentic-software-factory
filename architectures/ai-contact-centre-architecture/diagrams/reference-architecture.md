# AI Contact Centre — Reference Diagrams

## 1. Channel and capability architecture
~~~mermaid
flowchart TB
 subgraph Channels
  V[Voice / telephony]
  C[Web chat]
  M[Digital messaging]
 end
 subgraph CC[Dynamics 365 Contact Center]
  ENTRY[Channel entry / IVR]
  ROUTE[Unified routing / queues]
  DESK[Representative workspace]
  SUP[Supervisor workspace]
  COP[Native Copilot assistance]
 end
 subgraph Intelligence
  SELF[Self-service agent]
  KNOW[Enterprise knowledge retrieval]
  MODEL[Approved model services]
  QA[Quality / conversation insights]
 end
 subgraph Business
  CRM[Dynamics 365 Customer Service]
  DV[(Dataverse)]
  API[APIM / governed business APIs]
 end
 V & C & M --> ENTRY --> ROUTE
 ENTRY <--> SELF
 ROUTE --> DESK
 DESK <--> COP
 COP <--> KNOW
 SELF <--> KNOW
 KNOW --> MODEL
 DESK <--> CRM
 CRM --> DV
 SELF --> API
 DESK --> QA
 SUP --> QA
 OBS[Contact Center analytics / Monitor / Sentinel] <-->|telemetry| CC
 OBS <-->|telemetry| Intelligence
~~~

## 2. Voice self-service and handoff
~~~mermaid
sequenceDiagram
 actor Customer
 participant CC as Contact Center
 participant Bot as Self-service agent
 participant KB as Knowledge
 participant CRM as Customer Service
 actor Rep as Representative
 Customer->>CC: Start voice interaction
 CC->>CC: Channel and configured verification
 CC->>Bot: Route eligible intent
 Bot->>KB: Search authorized knowledge
 KB-->>Bot: Grounded content and references
 Bot-->>Customer: Answer or clarify
 alt Resolved and policy permits
  Bot->>CRM: Bounded approved update if enabled
  Bot-->>Customer: Confirm outcome
 else Human handoff / uncertainty
  Bot->>CC: Handoff request and minimal context
  CC->>Rep: Route conversation
  Rep->>CRM: Review authorized context
  Rep-->>Customer: Continue conversation
 end
~~~

## 3. Representative assist and wrap-up
~~~mermaid
sequenceDiagram
 participant CC as Contact Center
 actor Rep as Representative
 participant Cop as Copilot
 participant KB as Knowledge
 participant CRM as Customer Service
 participant QA as Quality analytics
 CC->>Rep: Deliver routed conversation
 CC->>Cop: Conversation context per product configuration
 Cop->>KB: Retrieve approved guidance
 KB-->>Cop: Authorized passages and citations
 Cop-->>Rep: Suggested response / next action
 Rep->>Customer: Human-reviewed response
 CC->>Cop: Conversation ends
 Cop-->>Rep: Summary and wrap-up suggestion
 Rep->>CRM: Review and save approved update
 CC->>QA: Conversation/interaction data
 QA-->>Rep: Supervisor insight / review cue
~~~

## 4. Failure and escalation policy
Escalate on failed verification, low intent confidence, missing/conflicting knowledge, customer request, safety/policy trigger, high-impact action, service outage or configured turn/time limit. Never treat caller ID or transcript text as proof of customer identity.
