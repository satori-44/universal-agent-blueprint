# Architecture reference

## Logical layers

1. **Interface:** CLI, API, chat UI, event consumer, or embedded library.
2. **Agent contract:** identity, mission, policy, inputs, outputs, acceptance criteria.
3. **Orchestrator:** lifecycle, planning, state transitions, routing, budgets, cancellation.
4. **Cognitive services:** model adapter, context assembly, structured reasoning, decision support.
5. **Capability layer:** tools, specialist skills, subagents, protocols.
6. **Knowledge layer:** source connectors, ingestion, indexing, retrieval, citations.
7. **Memory layer:** working, episodic, semantic, and procedural state.
8. **Governance:** identity, authorization, approval, sandboxing, audit.
9. **Operations:** evaluation, tracing, metrics, deployment, persistence.

These are logical boundaries, not mandatory processes or microservices. A small agent may implement them in one process while retaining clear interfaces.

## Design constraints

- Separate policy from model-generated proposals.
- Separate orchestration from provider-specific SDK calls.
- Keep tools deterministic where possible and validate their inputs/outputs.
- Make state and side effects inspectable.
- Support cancellation, timeouts, budgets, and idempotency.
- Version agent configuration, tool contracts, prompts, and memory schemas.
- Distinguish durable business data from model context and conversational history.

## Reference flow

`request → authenticate → classify → assemble context → plan → authorize → execute → verify → persist → respond`

A plan is advisory until policy authorizes its actions. Verification must use independent evidence where practical.
