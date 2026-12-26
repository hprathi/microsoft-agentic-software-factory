# Security, Reliability and Operations — Multi-Agent Platform

## Security
Separate human, agent runtime, MCP server and downstream workload identities. Use delegated identity where required and supported; otherwise workload identity plus explicit actor/record authorization. APIM validates tokens, allowed operations, quotas, payload size and network policies. Business service reauthorizes every command. Tool allowlists and server registry are reviewed/versioned. Model planning and tool descriptions are not security controls.

## Reliability
Use sync APIs for bounded reads/writes; Service Bus for durable commands and buffering; Event Grid for event routing when semantics fit. Assume at-least-once delivery. Implement application idempotency even if broker duplicate detection is enabled. Use sessions only where ordered related processing is required. DLQ has named owner, alerts, diagnosis and controlled replay. Use outbox/inbox where publishing must be consistent with local transaction. Use saga state and compensation for multi-system workflows.

## NFR starting targets
| Dimension | Initial target |
|---|---|
| Read tool latency | p95 ≤ 3 seconds excluding model reasoning |
| Async command acknowledgement | p95 ≤ 2 seconds |
| API availability | 99.9% target subject to tier/dependencies |
| Normal event processing | 99% within 2 minutes |
| Duplicate side effects | Zero in idempotency/concurrency tests |
| Traceability | 100% command/event correlation |
| Custom workflow recovery | Proposed RTO 4h / RPO 1h |

## Observability
Trace agent/tool/APIM/function/message consumer. Capture operation, tool version, caller category, authorization outcome, latency, retry count, queue age, DLQ count, correlation ID and result class. Avoid logging prompt bodies, secrets or personal data by default.

## Runbooks
MCP server unavailable; invalid token/audience; downstream API outage; APIM throttling; Service Bus backlog; poison message; duplicate command; schema mismatch; secret rotation; suspected tool abuse; prompt injection; rollback tool version; DLQ replay.

## Change management
Version MCP schemas and REST APIs. Prefer additive changes; deprecate with published timeline. Canary tool releases. Re-run contract, security, model behavior and end-to-end tests for any schema, tool description or auth change.
