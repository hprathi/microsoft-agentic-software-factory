# Conversation Context and Integration Contracts

## Handoff context envelope (logical, not native product schema)
~~~json
{
  "conversationId": "opaque-guid",
  "channel": "voice",
  "queueId": "queue-guid",
  "customerReference": "authorized-reference",
  "caseReference": "authorized-reference",
  "intent": "billing-question",
  "authenticationState": "verified",
  "language": "en",
  "summary": "Minimal factual issue summary",
  "knowledgeReferences": ["approved-source-id"],
  "actionsTaken": [{"action":"read-status","result":"success"}],
  "handoffReason": "customer-requested-human",
  "correlationId": "trace-guid"
}
~~~
Do not pass payment credentials, authentication secrets or unnecessary personal data in handoff context.

## Integration patterns
| Interaction | Pattern | Rule |
|---|---|---|
| Customer/case lookup | Supported product connector/API | Reauthorize record |
| Knowledge | Secured retrieval API | ACL before model context |
| Low-risk read | Synchronous API | Tight timeout and rate limit |
| Consequential write | Human-confirmed command API | Approval and audit |
| Conversation events | Supported product event/export | Versioned schema, minimization |
| Analytics | Product analytics / governed export | Role access and retention |
| Telephony/CRM | Certified/supported integration | Validate support and ownership |

## Custom API examples
GET /v1/customers/{customerRef}/service-context — minimum authorized context.
POST /v1/conversations/{conversationId}/handoff-context — validate and persist approved context.
POST /v1/cases/{caseId}/draft-update — draft only.
POST /v1/cases/{caseId}/confirm-update — commit after representative approval.

Commands require actor authentication, record authorization, idempotency, optimistic concurrency and correlation ID. A custom event adapter can normalize supported native event interfaces; do not assume the platform emits the illustrative envelope directly.
