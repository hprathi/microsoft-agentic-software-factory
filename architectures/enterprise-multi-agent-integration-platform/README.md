# 04 — Enterprise Multi-Agent Integration Platform
**Reference architecture | v1.0 | 26 December 2026**

## Executive proposition
A governed platform that exposes enterprise business capabilities to AI agents through bounded APIs and Model Context Protocol (MCP) tools, while using asynchronous messaging for durable workflows and events. Agent reasoning is separated from business authorization and transaction execution.

## Outcomes
Reuse enterprise capabilities across agents; standardize discovery/authentication/authorization/versioning; reduce point-to-point connectors; support resilient workflows; make agent and tool privileges auditable.

## Technology responsibilities
Copilot Studio / Azure AI Foundry agent runtime; MCP clients and servers; Azure API Management as API/MCP gateway where supported; Azure Functions or App Service for business services; Service Bus for durable commands/events; Event Grid for event routing; Entra ID and managed identities; Key Vault; Azure API Center for catalogue; Azure Monitor/App Insights/Sentinel.

## Architecture principles
- MCP is a protocol, not an authorization model.
- Business services enforce authorization and invariants.
- Tool schemas are narrow, typed, versioned and documented.
- Separate read tools from write tools.
- Human confirmation for material or irreversible operations.
- Assume at-least-once message delivery; consumers must be idempotent.
- Use synchronous APIs for bounded operations and messaging for durable asynchronous work.
- Model multi-system transactions as explicit sagas, not fictitious atomic tool calls.

## Documentation
- [Reference architecture diagrams](diagrams/reference-architecture.md)
- [MCP tool and API contracts](design/mcp-api-contracts.md)
- [Security, reliability and operations](design/security-reliability-operations.md)
- [Test strategy](assurance/test-strategy.md)
- [Microsoft Learn references](references/microsoft-learn.md)

## Product caveat
APIM MCP capabilities evolve. Microsoft documents exposing REST APIs as MCP tools and notes limits in supported capabilities (including tools versus resources/prompts and workspace limitations). Validate service tier, region, gateway mode, authentication, protocol version and current GA/preview state.

**Status:** Reference design only; no deployed MCP server or agent mesh is claimed.
