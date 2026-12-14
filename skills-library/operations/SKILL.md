---
name: agent-operations
description: Operate long-running, scheduled, and event-driven agents reliably.
---
# Agent Operations Skill

1. Classify work as request/response, background, scheduled, or event-driven.
2. Use durable workflow state for tasks that must survive restarts.
3. Define idempotency keys, bounded retries, backoff, and dead-letter behavior.
4. Persist checkpoints and propagate cancellation.
5. Set concurrency, rate, cost, and execution budgets.
6. Add health checks, structured logs, traces, and actionable alerts.
7. Document deployment, secrets, backup/restore, migrations, and rollback.

Candidate orchestration: Temporal or an existing workflow/queue platform when durable execution is required. Avoid adding a workflow engine for short synchronous tasks.