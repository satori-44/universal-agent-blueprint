# Evaluation and operations

## Evaluation layers

- Contract/schema validation.
- Unit and integration tests for tools and adapters.
- Task suites with representative and adversarial cases.
- Retrieval precision/recall, groundedness, citation correctness, freshness.
- Safety and authorization tests, including prompt injection.
- Regression tests for plans, outputs, tool selection, and side effects.
- Human review for subjective or high-impact outcomes.

Track success rate, task completion, factuality, tool error rate, latency, token/cost use, retries, approval rate, and safety violations. Use versioned datasets and reproducible runs. LLM-as-judge is a signal, not ground truth.

## Observability

Trace each task across model calls, tool calls, retrieval, handoffs, approvals, and verification. Redact secrets and sensitive content. Prefer OpenTelemetry-compatible instrumentation and avoid binding the core architecture to one observability vendor.

## Operations

Use durable workflows/queues for long-running or scheduled tasks. Implement retries, idempotency, dead-letter handling, cancellation, checkpointing, health checks, and graceful shutdown. Document deployment, backup/restore, migrations, and rollback.
