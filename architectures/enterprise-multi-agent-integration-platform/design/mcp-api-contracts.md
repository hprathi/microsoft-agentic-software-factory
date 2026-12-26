# MCP and API Contracts — Multi-Agent Platform

## Tool design
A tool represents one bounded business capability, not a generic database or shell. Define name, purpose, typed input/output, side effects, authorization, idempotency, timeout and errors. Separate reads from writes. Require confirmation for material or irreversible operations.

## Example catalogue
| Tool | Purpose | Side effect | Authorization |
|---|---|---|---|
| get_project_summary | Read permitted project summary | None | Project read |
| find_resource_candidates | Shortlist eligible resources | None | Project/resource scope |
| create_resource_request | Create staffing request | Write | Project manager |
| propose_resource_booking | Create proposal | Draft only | Resource manager |
| confirm_resource_booking | Commit approved booking | Write | Approval + booking permission |
| search_enterprise_knowledge | Retrieve authorized passages | None | Document ACL |
| submit_case_update | Apply allowlisted case update | Write | Case access + operation policy |

## Example MCP tool schema
~~~json
{
  "name": "find_resource_candidates",
  "description": "Find eligible candidates for authorized demand. Does not create bookings.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "demandId": {"type":"string","format":"uuid"},
      "top": {"type":"integer","minimum":1,"maximum":20}
    },
    "required": ["demandId"],
    "additionalProperties": false
  }
}
~~~

Never expose arbitrary SQL, OData, shell, unrestricted HTTP fetch or generic record-update tools.

## REST contract conventions
Use OpenAPI as source of truth; version APIs; validate Entra token audience/scopes/app roles; typed problem responses; Idempotency-Key for commands; ETag/version for concurrency; correlation ID propagation; pagination and request limits; explicit rate limits/timeouts.

Example command: POST /v1/projects/{projectId}/resource-requests with roleId, skills, startDate, endDate, effortHours, priority and reason. Service derives actor from token and validates project access, business rules and duplicate request.

## Event envelope
Use versioned CloudEvents-compatible id, source, type, subject, time, schema version and minimal data. Consumers fetch details via secured APIs.

## Error behavior
400 invalid schema; 401/403 identity or permission failure; 404 not visible/not found; 409 version conflict; 422 business rule; 429 throttling; 5xx transient failure. Agent must not retry authorization errors using broader identity.

## MCP validation
Test protocol negotiation, transport, tool listing/calling, auth, authorization, cancellation, timeout, pagination and server capability. Validate APIM current support for tools/resources/prompts and tier/workspace constraints.
