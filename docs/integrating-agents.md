# Integrating an agent into an existing project

1. Inspect repository structure and local instructions.
2. Map existing auth, model clients, persistence, search, tools, queues, logging, tests, and deployment.
3. Identify capability gaps; reuse existing services where suitable.
4. Define the smallest integration boundary and migration plan.
5. Implement adapters matching project language and conventions.
6. Preserve current APIs and behavior; avoid parallel infrastructure.
7. Add contract, integration, regression, and security tests.
8. Document configuration, permissions, data flow, operations, and rollback.
9. Run tests and report exact commands/results, including checks not run.

Do not force a greenfield architecture onto a mature codebase.