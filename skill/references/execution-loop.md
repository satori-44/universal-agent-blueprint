# Agentic execution loop

A robust loop is bounded, observable, and interruptible. Every agent role applies first-principles thinking as part of this loop; it is not an optional planner-only feature.

1. **Intake:** validate request, identity, context, and task scope.
2. **Understand:** identify objective, intended outcome, constraints, ambiguity, and expected deliverable.
3. **Ground:** separate verified facts, user-provided constraints, assumptions, estimates, and unknowns. Identify what evidence is needed.
4. **Decompose:** break non-trivial work into fundamental components, causal relationships, dependencies, resources, and failure conditions.
5. **Derive:** generate viable approaches from the objective and constraints rather than defaulting to a familiar framework, tool, or template. Compare the simplest sufficient option with alternatives.
6. **Plan:** produce ordered steps, dependencies, risks, and completion tests. State material assumptions and disconfirming checks.
7. **Select:** choose a capability or tool for the next step based on its necessity and expected value.
8. **Authorize:** enforce user, agent, tool, resource, and autonomy permissions.
9. **Execute:** invoke one action with typed inputs, timeout, and idempotency where relevant.
10. **Observe:** capture result, errors, duration, token/cost usage, and side effects.
11. **Verify:** compare result against the step's acceptance criteria and check whether observations support the original assumptions.
12. **Replan:** update the plan when evidence invalidates assumptions; cap retries and cycles. Do not preserve a failed plan for consistency's sake.
13. **Persist:** store only useful, permitted state and provenance.
14. **Finish:** return the artifact/result, concise decision rationale, supporting evidence, verification status, limitations, and next action.

## Required loop controls

- Maximum steps, wall-clock time, token/cost budget, tool-call budget.
- Per-tool timeout and retry policy; exponential backoff only for transient failures.
- No blind retries for non-idempotent actions.
- Explicit terminal states: succeeded, failed, blocked, cancelled, awaiting approval, partial.
- Human interrupt and cancellation propagation.
- Loop detection and repeated-action detection.
- Checkpointing for long-running tasks.
- Independent verification for high-impact outputs.
- Evidence-aware assumption updates and a concise decision record for non-trivial tasks.

A model deciding to stop is not the only stop condition. The orchestrator must enforce hard limits. First-principles reasoning does not require revealing hidden chain-of-thought; expose useful evidence and decisions instead.
