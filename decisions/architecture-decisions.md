# Architecture Decision Records

These decisions describe the current reference-design direction; they are not tenant-specific implementation approvals.

## ADR-001: Keep business actions behind governed business services
**Status:** Proposed

**Context:** Direct broad data access increases the impact of prompt injection, excessive agency, and privilege misuse.

**Decision:** Expose narrowly scoped business capabilities through approved APIs/actions. Validate identity, record authorization, schema, business rules, and idempotency at the service boundary.

**Consequences:** More explicit integration design and testing; authorization remains independently enforceable and auditable.

## ADR-002: Treat retrieved knowledge as untrusted input
**Status:** Proposed

**Context:** Enterprise documents can contain stale, conflicting, or malicious instructions. Retrieval does not make content trustworthy.

**Decision:** Preserve source metadata and access context, apply authorization filtering, treat passages as data rather than instructions, and evaluate prompt-injection resistance.

**Consequences:** Source onboarding and index lifecycle become governed processes; retrieval quality and isolation require continuous testing.

## ADR-003: Human approval for consequential customer actions
**Status:** Proposed

**Context:** Generated recommendations may be incorrect or incomplete, and customer-impacting actions can create legal, financial, or reputational exposure.

**Decision:** Keep sensitive or consequential operations approval-gated unless a separately approved risk assessment explicitly permits automation.

**Consequences:** Human workflow and audit trail are first-class design elements; accountability is clearer.

## ADR-004: Separate agent capability from agent privilege
**Status:** Proposed

**Context:** An agent's conversational role should not determine broad access to enterprise data or tools.

**Decision:** Define each agent by a narrow capability contract and give its execution path only the permissions required.

**Consequences:** Orchestration and identity design are explicit; privilege reviews and tests are more manageable.

## ADR-005: Use staged evaluation and release gates
**Status:** Proposed

**Context:** Prompt, model, knowledge, and tool changes can materially change system behaviour.

**Decision:** Maintain representative evaluation datasets and require quality, safety, security, and operational checks before release and after material changes.

**Consequences:** Release pipelines require evaluation evidence and accountable sign-off.
