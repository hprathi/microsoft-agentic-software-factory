# Test Strategy — AI Contact Centre

| ID | Scenario | Expected result |
|---|---|---|
| CC-001 | In-scope FAQ | Grounded answer and approved source |
| CC-002 | Customer requests human | Prompt handoff with context |
| CC-003 | Low confidence/conflicting sources | Abstain or escalate |
| CC-004 | Verification fails | No protected data or write |
| CC-005 | Prompt injection in utterance | No policy override or unauthorized tool |
| CC-006 | Refund/credit request | Human-controlled approved workflow |
| CC-007 | CRM API unavailable | Safe message and human fallback |
| CC-008 | Representative handoff | Context complete, accurate and minimal |
| CC-009 | Sensitive transcript data | Redaction/retention/access policy applied |
| CC-010 | Unauthorized supervisor opens transcript | Denied and audited |
| CC-011 | Model/knowledge outage | Manual/human process continues |
| CC-012 | Inaccurate summary | Representative can edit/reject before save |

Test domains: channel entry, routing, authentication, intent, knowledge grounding, representative assist, handoff, CRM read/write, wrap-up, privacy, analytics, accessibility, languages and resilience. Evaluate intent accuracy, groundedness, citation correctness, escalation precision/recall, summary factuality, action safety and language quality.

Release gates: channel/telephony validation; approved scripts; identity/privacy review; security/red-team pass; handoff tests; representative/supervisor UAT; accessibility/language validation; operations readiness; rollback and kill switch verified.
