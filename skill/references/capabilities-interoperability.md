# Tools, skills and interoperability

## Tools

A tool is an executable capability with a stable contract: name, purpose, typed input/output, authorization scope, side-effect classification, timeout, retry/idempotency behavior, error model, and audit metadata.

Prefer narrow tools over unrestricted shell/browser/database access. Validate both arguments and returned data. Separate read and write permissions.

## Skills

A skill is reusable domain procedure and context: when to use it, instructions, references, scripts, examples, and constraints. Keep the entry point concise and load detailed material only when relevant. Agent Skills-style packaging is a useful portable convention, not a runtime dependency.

## Protocols

- **MCP:** standardized connection to tools and contextual resources.
- **A2A:** agent-to-agent discovery and task communication.
- **OpenAPI / JSON Schema:** typed service and payload contracts.
- **OpenTelemetry:** portable traces and telemetry conventions.
- **AG-UI and related UI protocols:** consider only when a live agent interface needs streaming state/events.

Protocol support must be selected for actual interoperability needs; do not add protocol layers for decoration. Authenticate peers, constrain tool exposure, validate messages, and preserve trace identity across handoffs.
