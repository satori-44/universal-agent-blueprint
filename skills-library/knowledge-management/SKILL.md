---
name: knowledge-management
description: Build permission-aware ingestion, retrieval, and memory systems with provenance and measurable quality.
---
# Knowledge Management Skill

1. Identify source systems, formats, ownership, permissions, freshness, and retention.
2. Preserve provenance and structure through parsing and chunking.
3. Choose lexical, vector, hybrid, or graph retrieval based on query patterns.
4. Enforce access filters before content reaches model context.
5. Rerank only when evaluation shows a quality gain worth the latency/cost.
6. Cite retrieved sources and retain source-to-chunk mappings.
7. Evaluate retrieval relevance, groundedness, freshness, and leakage.
8. Treat memory as a governed data product with correction and deletion controls.

Candidate ecosystem: LlamaIndex/Haystack for ingestion/retrieval frameworks; Qdrant or pgvector for vector search; Graphiti for temporal relations; Mem0 or Letta for agent memory. Compare with existing project infrastructure first.