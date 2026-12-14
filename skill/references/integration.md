# Existing-project integration

1. Map the repository: entry points, modules, dependency manager, runtime, test conventions, auth, storage, queues, model clients, logging, deployment.
2. Identify what already solves each required capability.
3. Record constraints: language/runtime versions, licenses, hosting, data residency, cost, latency, network, offline needs.
4. Propose the smallest change set and preserve established conventions.
5. Implement behind existing interfaces or introduce a thin adapter.
6. Reuse identity, secrets, persistence, telemetry, and deployment where appropriate.
7. Add migrations only when necessary; preserve backward compatibility.
8. Test existing behavior and agent-specific behavior.
9. Update docs, config examples, operational runbooks, and rollback steps.

Do not scaffold a parallel app, duplicate an existing model client, replace the project's framework, or migrate databases unless the task requires it and the trade-off is explained.
