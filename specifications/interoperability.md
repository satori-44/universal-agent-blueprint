# Interoperability

Use standards when they solve a concrete boundary problem.

| Standard/protocol | Intended boundary | Notes |
|---|---|---|
| JSON Schema | Structured data contracts | Validate inputs and outputs |
| OpenAPI | HTTP service contracts | Useful for external APIs |
| MCP | Tools/resources exposed to model clients | Treat servers and tool results as untrusted |
| A2A | Agent-to-agent task exchange | Authenticate peers and constrain delegation |
| OpenTelemetry | Traces and telemetry | Redact sensitive data |
| Agent Skills convention | Portable procedural knowledge | Keep runtime permissions separate |

Do not require every agent to implement every protocol. Maintain adapter boundaries and version compatibility.
