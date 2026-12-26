# Enterprise AI Architecture Review Checklist

Use at discovery, detailed design, pre-production, and material-change reviews.

## Business and scope
- [ ] Business owner, service owner, users, and target process are named.
- [ ] Outcomes and baseline KPIs are documented.
- [ ] In-scope/out-of-scope capabilities are explicit.
- [ ] Autonomy level and human approval points are defined.

## Architecture and integration
- [ ] Context, container, deployment, sequence, and data-flow views exist as appropriate.
- [ ] Trust boundaries and external dependencies are identified.
- [ ] API, event, agent, and data contracts are versioned.
- [ ] Timeouts, retries, idempotency, throttling, and dead-letter handling are designed.
- [ ] Failure and degraded-mode journeys are documented.

## Identity and security
- [ ] Human, agent, workload, and administrator identities are distinguished.
- [ ] Least privilege and server-side authorization are demonstrated.
- [ ] Secrets are not embedded in prompts, flows, or source code.
- [ ] Prompt injection, data leakage, excessive agency, and tool misuse are tested.
- [ ] DLP, network, logging, and privileged access controls are reviewed.

## Data and knowledge
- [ ] Sources have owners, classification, retention, and permitted audiences.
- [ ] Retrieval controls prevent cross-user/customer leakage.
- [ ] Ingestion, re-indexing, deletion, and stale-content handling are defined.
- [ ] Personal data is minimized in prompts and telemetry.
- [ ] Data quality, lineage, and source references are testable.

## AI quality and safety
- [ ] Evaluation data reflects real journeys and edge cases.
- [ ] Groundedness, citation accuracy, task success, and abstention are measured.
- [ ] Human escalation and correction are supported.
- [ ] Model, prompt, tool, and source changes trigger reassessment.
- [ ] Cost, rate, and quota controls are configured.

## Operations and delivery
- [ ] Numeric SLOs, capacity assumptions, and recovery objectives are approved.
- [ ] Dashboards, alerts, on-call ownership, and runbooks exist.
- [ ] ALM, environment separation, release approvals, and rollback are tested.
- [ ] Security, privacy, performance, and resilience evidence is retained.
- [ ] Production service owner accepts operational responsibility.

For every unresolved item, record owner, due date, risk, mitigation, and approval authority. A design statement alone does not prove a control; identify the configuration or test evidence.
