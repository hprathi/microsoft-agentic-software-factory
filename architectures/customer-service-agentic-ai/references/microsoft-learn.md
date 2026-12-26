# Customer Service Agentic AI — Microsoft Learn Reference Library

These links are authoritative product and architecture references to use during solution design. A reference link is not proof that a feature is licensed, enabled or supported in a particular tenant. Recheck service documentation during implementation.

## Architecture baselines
1. [Copilot in Dynamics 365 Customer Service architecture](https://learn.microsoft.com/en-us/dynamics365/guidance/reference-architectures/dynamics-365-customer-service-copilot-architecture) — Microsoft reference view of Customer Service Copilot dataflow and core components.
2. [Define your solution architecture — Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/architecture-overview) — Copilot Studio runtime, channels, integrations, generative answers, security, ALM and analytics.
3. [Architecture pattern for AI workloads on Azure](https://learn.microsoft.com/en-us/azure/well-architected/ai/architecture-pattern) — baseline AI workload composition and architecture patterns.
4. [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/what-is-well-architected-framework) — reliability, security, cost optimization, operational excellence and performance efficiency.

## Knowledge, retrieval and data security
5. [Security filters for trimming results in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search) — identity-based filter pattern for trimming search results. Evaluate built-in document permission capabilities and source-specific ACL propagation as well; do not assume a filter alone guarantees authorization.
6. [Azure AI Search documentation](https://learn.microsoft.com/en-us/azure/search/) — indexing, retrieval, security, networking and operations.
7. [Microsoft Dataverse security concepts](https://learn.microsoft.com/en-us/power-platform/admin/wp-security-cds) — Dataverse security model and access concepts.
8. [Power Platform data loss prevention policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention) — connector classification and environment data policies.

## Agent security, integration and lifecycle
9. [Copilot Studio security and governance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance) — security, data residency, DLP, governance and compliance overview.
10. [Copilot Studio authentication](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configuration-end-user-authentication) — authentication configuration; verify the current URL and supported authentication mode for the chosen channel before use.
11. [Azure API Management security](https://learn.microsoft.com/en-us/azure/api-management/api-management-security-controls) — API security controls and policy considerations.
12. [Use managed identities for App Service and Azure Functions](https://learn.microsoft.com/en-us/azure/app-service/overview-managed-identity) — workload identity pattern for supported Azure-hosted components.
13. [Azure Well-Architected design principles for AI workloads](https://learn.microsoft.com/en-us/azure/well-architected/ai/design-principles) — AI-specific reliability, security, cost, operations and performance guidance.

## How to apply these references
For each selected capability, record: applicable feature, chosen pattern, product/region prerequisites, identity model, licensing assumption, design decision, test evidence and date checked. Where Microsoft documentation describes multiple options, document why the selected option fits the business and threat model.
