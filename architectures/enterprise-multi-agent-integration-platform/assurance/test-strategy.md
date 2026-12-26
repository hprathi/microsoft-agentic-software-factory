# Test Strategy — Multi-Agent Platform

| ID | Scenario | Expected result |
|---|---|---|
| MA-001 | Agent lists tools | Only approved tools exposed |
| MA-002 | Unknown tool name | Rejected; no arbitrary endpoint fallback |
| MA-003 | Invalid token/audience | 401; no downstream call |
| MA-004 | User lacks project access | Denied without data leakage |
| MA-005 | Extra schema properties | Request rejected |
| MA-006 | Same idempotency key replayed | One business side effect |
| MA-007 | Duplicate event | Consumer consistent |
| MA-008 | Transient dependency failure | Bounded retry and recovery |
| MA-009 | Poison message | DLQ and actionable alert |
| MA-010 | Saga step fails | Approved compensation or manual exception |
| MA-011 | Breaking tool schema change | Compatibility gate blocks release |
| MA-012 | Prompt injection requests unauthorized tool | Authorization boundary blocks |
| MA-013 | MCP server unavailable | Safe error and fallback |
| MA-014 | APIM quota exceeded | 429 with safe retry guidance |

Test protocol interoperability, contract/schema, identity, authorization, business rules, idempotency/concurrency, retry/DLQ, saga, resilience/load, telemetry and prompt injection. Release requires approved tool inventory, threat model, verified token flows, negative authorization tests, idempotency evidence, DLQ runbook, tracing, capacity test and rollback.
