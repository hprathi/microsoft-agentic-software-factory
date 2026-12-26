# 06 — AI Contact Centre Architecture
**Reference architecture | v1.0 | 26 December 2026**

## Executive proposition
A Copilot-first contact centre architecture combining voice and digital channels, customer context, routing, self-service, representative assistance, knowledge retrieval, quality insights and operational analytics. Dynamics 365 Contact Center is the engagement/routing platform. Dynamics 365 Customer Service and Dataverse provide case/customer records when included in the selected topology.

## Outcomes
Improve customer effort and first-contact resolution; reduce after-call work; improve knowledge access and response consistency; support supervisors with quality insights; preserve context during human handoff.

## Functional journeys
Inbound voice/chat → configured verification → intent and routing → self-service or human queue → representative assist → summary and wrap-up → approved CRM update → quality and operations analytics.

Escalate on low confidence, conflicting/absent knowledge, customer request, policy trigger, high-impact transaction, failed integration or turn/time limit. Preserve minimum required context.

## Microsoft responsibilities
Dynamics 365 Contact Center for channels/routing; Customer Service + Dataverse for case/customer record where in scope; native Copilot capabilities for product-supported assist; Copilot Studio for custom agents; Azure AI Foundry where justified; Azure AI Search for permission-aware knowledge; APIM/Functions/Service Bus for bounded integration; Entra ID for workforce identity; product analytics and Azure Monitor/App Insights/Sentinel for operations.

## Product topology decision
Decide embedded versus standalone Contact Center and whether Customer Service is the CRM. Feature availability differs by topology. Validate licensing, channels, telephony provider, languages, region, routing and Copilot matrix before sign-off.

## Documentation
- [Reference architecture and conversation flows](diagrams/reference-architecture.md)
- [Conversation context and integration contracts](design/conversation-integration.md)
- [Security, privacy, NFR and operations](design/security-nfr-operations.md)
- [Test and quality strategy](assurance/test-strategy.md)
- [Microsoft Learn references](references/microsoft-learn.md)

AI suggestions are assistive unless a separately approved automation case exists. Human representatives retain accountability for commitments, refunds/credits and other consequential decisions.
