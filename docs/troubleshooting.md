# Troubleshooting

## Agent loops without finishing
Enforce hard step/time/tool/cost limits, terminal states, repeated-action detection, and explicit acceptance tests. Inspect traces for repeated tool calls or invalid replanning.

## Poor retrieval
Inspect parsing, chunk boundaries, metadata filters, source permissions, embedding compatibility, hybrid retrieval, reranking, and citation mapping. Evaluate with a fixed query set before changing infrastructure.

## Unsafe tool execution
Move authorization outside the model, narrow tool scopes, validate arguments/results, add approval gates, and test indirect prompt injection and tool poisoning.

## Integration conflicts
Re-check project conventions and existing services. Prefer a thin adapter and small changes over introducing a second runtime, database, or auth system.

## Provider or framework changes
Keep adapters isolated, pin tested versions, run contract and regression tests, and record migration/rollback steps.