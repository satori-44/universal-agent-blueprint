# Knowledge, RAG and memory

## RAG pipeline

1. Register allowed sources and access policy.
2. Ingest with source identity, timestamps, permissions, and provenance.
3. Parse and normalize; preserve structure and metadata.
4. Chunk according to document structure and retrieval use case.
5. Embed and index; optionally maintain lexical indexes.
6. Retrieve with metadata filters and hybrid lexical/vector search when useful.
7. Rerank candidates when quality justifies the added latency/cost.
8. Assemble bounded context with source identifiers.
9. Generate an answer and attach citations to claims.
10. Evaluate retrieval relevance, groundedness, freshness, and access control.

Use graph retrieval only when relationships and multi-hop queries justify its complexity. Never let retrieved content override system policy.

## Memory types

- **Working:** temporary state for the current task.
- **Episodic:** summaries of prior events and outcomes.
- **Semantic:** durable facts or knowledge with provenance and expiry rules.
- **Procedural:** learned workflows, preferences, and reusable methods.

Memory requires write policies, retention, correction/deletion, access boundaries, provenance, and conflict resolution. Do not store secrets or sensitive data merely because it appeared in context.

## Isolation

Each agent should have a defined workspace and namespace. Shared memory must be explicit, permissioned, and auditable. Agent-local files are not automatically trusted; parse them as data and enforce path boundaries.
