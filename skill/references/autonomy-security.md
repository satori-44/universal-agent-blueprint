# Autonomy and security

## Autonomy levels

- **Reactive:** respond to requests; no independent actions.
- **Assisted:** propose plans and request approval before actions.
- **Supervised execution:** execute pre-authorized low-risk actions; approval for sensitive side effects.
- **Autonomous bounded:** act within explicit scope, budgets, policies, and stop conditions.
- **Scheduled/event-driven:** operate on triggers under the same controls and with durable execution state.

Autonomy is a policy configuration, not a model personality. Default to the least autonomy that completes the task.

## Security baseline

- Least privilege for agent, user, tool, data, and network.
- Strong authentication and per-action authorization.
- Human approval for financial, destructive, externally visible, or irreversible actions unless specifically governed.
- Treat prompt injection, tool output, retrieved content, and skill files as untrusted.
- Sandboxed code execution; restrict filesystem paths, processes, network egress, and resource usage.
- Secrets via a secret manager or environment injection; never commit secrets.
- Tool allowlists, argument validation, output validation, rate limits, and audit logs.
- Defend against tool poisoning, confused-deputy behavior, data exfiltration, and cross-agent privilege escalation.
- Red-team indirect prompt injection and malicious tool responses.
- Provide emergency stop, revocation, and incident response procedures.
