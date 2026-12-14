# Agentic execution loop

A robust loop is bounded, observable, and interruptible.

1. **Intake:** validate request, identity, context, and task scope.
2. **Understand:** identify objective, constraints, ambiguity, and expected deliverable.
3. **Plan:** produce ordered steps, dependencies, risks, and completion tests.
4. **Select:** choose a capability or tool for the next step.
5. **Authorize:** enforce user, agent, tool, resource, and autonomy permissions.
6. **Execute:** invoke one action with typed inputs, timeout, and idempotency where relevant.
7. **Observe:** capture result, errors, duration, token/cost usage, and side effects.
8. **Verify:** compare result against the step's acceptance criteria.
9. **Replan:** update the plan when evidence invalidates assumptions; cap retries and cycles.
10. **Persist:** store only useful, permitted state and provenance.
11. **Finish:** return the artifact/result, evidence, limitations, and next action.

## Required loop controls

- Maximum steps, wall-clock time, token/cost budget, tool-call budget.
- Per-tool timeout and retry policy; exponential backoff only for transient failures.
- No blind retries for non-idempotent actions.
- Explicit terminal states: succeeded, failed, blocked, cancelled, awaiting approval, partial.
- Human interrupt and cancellation propagation.
- Loop detection and repeated-action detection.
- Checkpointing for long-running tasks.
- Independent verification for high-impact outputs.

A model deciding to stop is not the only stop condition. The orchestrator must enforce hard limits.
