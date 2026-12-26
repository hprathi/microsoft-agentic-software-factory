# Architecture Showcase Standard

Every portfolio project must meet this minimum bar before it is marked **architecture-complete**.

## Required document set
1. Executive brief and business outcomes.
2. Scope, assumptions, constraints and stakeholders.
3. Functional capability map and process journeys.
4. Context, container, deployment, sequence and trust-boundary diagrams.
5. Component responsibilities and technology decisions.
6. Data classification, ownership, lifecycle and logical model.
7. Integration catalogue with contracts, identity, error and versioning.
8. Security architecture, threat model, privacy and regulatory applicability.
9. NFRs, sizing assumptions, resilience, availability and recovery.
10. Cost/licensing assumptions and trade-offs.
11. ALM, deployment, monitoring, support and runbooks.
12. Test strategy, measurable acceptance criteria and traceability.
13. ADRs, open decisions and residual risks.

## Quality rules
- Separate facts, assumptions, design choices and unresolved decisions.
- Never imply a design was deployed or tested unless evidence exists.
- Do not invent tenant-specific product capabilities, licensing, quotas or numeric SLOs.
- Every important requirement maps to a design element and a verification method.
- Every control has an owner and evidence expectation.
- Use Microsoft product names accurately and validate current service capabilities before implementation.
- Include negative, failure, security and operational journeys—not only happy paths.

## Status definitions
- **Draft:** material sections missing or assumptions unvalidated.
- **Architecture baseline:** coherent logical design; important tenant-specific decisions remain.
- **Architecture-complete:** all required sections and traceability exist; independent review completed.
- **Validated:** selected design assumptions verified through documented tests or product/tenant validation.
- **Implemented:** actual deployment evidence exists. Never use this status for a paper design.

## Review checklist
- [ ] Business owner and outcomes
- [ ] Functional flows and exceptions
- [ ] Architecture diagrams and trust boundaries
- [ ] Data and integration contracts
- [ ] Identity and threat model
- [ ] NFRs, sizing and DR
- [ ] Licensing and cost assumptions
- [ ] ALM and operations
- [ ] Test strategy and acceptance thresholds
- [ ] Traceability and ADRs
- [ ] Assumptions and open decisions
- [ ] Status and evidence accurately represented
