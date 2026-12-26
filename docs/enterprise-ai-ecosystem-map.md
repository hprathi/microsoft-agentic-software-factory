# Connected Microsoft Enterprise AI Ecosystem

This portfolio is designed as a set of connected reference architectures rather than isolated demos.

## Capability map
~~~mermaid
flowchart TB
 subgraph Experience["Business experience layer"]
  CS[Customer Service Agentic AI]
  PO[Project Operations Resource Intelligence]
  CC[AI Contact Centre]
 end
 subgraph Agent["Agent and orchestration layer"]
  COP[Copilot Studio]
  FOUNDRY[Azure AI Foundry]
  MCP[Governed MCP tools]
 end
 subgraph Shared["Reusable enterprise capabilities"]
  RAG[Enterprise Knowledge / RAG]
  INT[Multi-Agent Integration Platform]
  DATA[Dataverse and business systems]
 end
 subgraph Foundation["Enterprise foundation"]
  ID[Entra ID and authorization]
  GOV[AI governance / threat controls]
  OPS[Monitoring / evaluation / ALM]
 end
 CS & PO & CC --> COP
 COP --> FOUNDRY
 COP --> MCP
 CS & PO & CC --> RAG
 MCP --> INT
 INT --> DATA
 RAG --> DATA
 ID -. identity .-> Agent
 GOV -. controls .-> Agent
 OPS -. assurance .-> Agent
 OPS -. assurance .-> Shared
~~~

## Reuse boundaries
| Shared capability | Reused by | Boundary |
|---|---|---|
| Enterprise RAG | Customer Service, Project Operations, Contact Centre | Source-specific ACL enforcement and classification; no universal index assumption |
| Integration/MCP | All business agents | Tool allowlist, schema, identity and business authorization |
| Dataverse | Customer Service and Project Operations | Separate business domains, environments and security roles |
| Entra ID | All services | Human, delegated and workload identities remain distinct |
| AI governance | All projects | Use-case risk assessment and release gate per workload |
| Observability | All projects | Correlation without indiscriminate prompt or personal-data logging |

## End-to-end architecture principles
1. Business applications remain systems of record.
2. Agents are experience/orchestration components, not privileged data services.
3. Authorization is enforced at the data and business-operation boundary.
4. Knowledge retrieval is permission-aware and lifecycle-managed.
5. Synchronous operations are bounded; long-running work uses durable messaging.
6. Human approval is required for consequential business actions unless a separately governed automation case is approved.
7. Model and prompt quality are evaluated independently from retrieval and business correctness.
8. Every project includes operational ownership, NFRs, test evidence and rollback.

## Portfolio interview narrative
The six projects show an enterprise architecture progression: start with a concrete business capability (Customer Service and Project Operations), extract shared foundations (knowledge and integration), apply them to a channel-rich contact centre, and govern the complete lifecycle through security, evaluation, ALM and operations.

## Validation status
The diagrams are logical reference views. They do not assert tenant deployment topology, service availability, licensing, API support or regulatory classification. Those must be verified for the target tenant, region and use case.
