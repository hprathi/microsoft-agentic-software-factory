# Security, Privacy, NFRs and Operations — AI Contact Centre

## Identity and verification
Separate workforce identity, customer verification, agent workload identity and telephony/channel identity. Authentication strength depends on channel and transaction risk. Caller ID or conversation ID is not proof of identity. Never infer verification from transcript text.

## Data protection
Classify voice recordings, transcripts, summaries, customer records and payment data. Define notice/consent, recording, retention, deletion, residency, access, redaction and legal hold. Prevent sensitive authentication/payment data from entering prompts, transcripts, model telemetry or general knowledge indexes. Restrict supervisor and quality analytics.

## AI safety
Treat customer speech/text and retrieved knowledge as untrusted input. Human approval for refunds, credits, cancellations, legal/financial commitments and exceptions unless separately approved. Bound autonomous scope, turns and timeouts. Ground answers in approved sources and abstain on uncertainty. Record model, prompt, knowledge and configuration versions.

## NFR starting targets
| Dimension | Initial target |
|---|---|
| Retrieval API | p95 ≤ 2 seconds |
| Agent assist | Within agreed live-conversation latency budget |
| Handoff | Required context preserved in 100% tested escalation |
| Availability | Align to selected Contact Center and Azure service SLAs |
| Transcript access | 100% role-authorized in tests |
| Recovery | Business-approved RTO/RPO for custom integration and analytics |

## Operations
Monitor queue wait, abandonment, transfer rate, self-service containment, first-contact resolution, average handle time, after-call work, knowledge success, escalation reasons, Copilot adoption, quality scores, latency, errors and cost. Segment carefully by channel/language/intent and avoid inappropriate employee performance inference.

Runbooks: telephony/channel outage, routing misconfiguration, bot loop, knowledge outage, unsafe answer, failed CRM write, transcript exposure, verification failure, regional degradation and analytics delay. Provide kill switch/disablement for custom agents and return to approved human handling.
