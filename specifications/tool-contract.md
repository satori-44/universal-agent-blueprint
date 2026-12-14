# Tool Contract

Every exposed tool MUST define:

- Stable identifier and version.
- Description and intended use.
- Typed input and output schemas.
- Authentication and authorization requirements.
- Read/write/destructive/external side-effect classification.
- Allowed resource scope.
- Timeout, rate limit, and retry semantics.
- Idempotency behavior.
- Error taxonomy and safe error representation.
- Audit fields and redaction rules.
- Test fixtures and contract tests.

Tool calls MUST be validated before execution and results treated as untrusted data. A model request is not authorization.
