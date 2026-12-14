# Agent capability and tooling matrix

These are role profiles, not fixed architectures. Select capabilities by task requirements and reuse project infrastructure first.

| Agent role | Core skills | Tool candidates | Verification focus |
|---|---|---|---|
| Planner / orchestrator | decomposition, dependency analysis, replanning, budget control | LangGraph or Pydantic AI; native state machine for simple cases | plan validity, loop bounds, recovery |
| Researcher | search strategy, source evaluation, triangulation, citations | Search APIs, Firecrawl, Playwright when needed | source quality, freshness, citation support |
| Knowledge / RAG | ingestion, parsing, chunking, hybrid retrieval, reranking | LlamaIndex or Haystack; Qdrant or pgvector | retrieval relevance, access filters, groundedness |
| Memory manager | episodic/semantic/procedural memory, temporal updates | Mem0, Letta, Graphiti | recall precision, conflict resolution, deletion |
| Software engineer | repo exploration, symbol navigation, edits, debugging, tests | Serena, GitHub MCP, language servers, terminal sandbox | test pass, diff review, no unrelated changes |
| Data analyst | profiling, SQL, statistics, reproducible notebooks | Python, pandas or Polars, DuckDB | assumptions, independent calculation, uncertainty |
| Documentation agent | API docs, architecture, tutorials, runbooks | Markdown, MkDocs, Docusaurus | examples build/run, docs-source consistency |
| Evaluator | datasets, regression, LLM metrics, red-team tests | promptfoo, DeepEval, Braintrust, Langfuse | reproducibility, judge calibration, regressions |
| Security agent | threat models, permission reviews, injection testing | OWASP guidance, OPA/Cedar, promptfoo | least privilege, abuse cases, auditability |
| Browser operator | navigation, extraction, safe form workflows | Playwright, browser-use or approved computer-use adapter | action authorization, state verification |
| Operations agent | schedules, durable workflows, retries, incident response | Temporal, queues, existing workflow platform | idempotency, recovery, observability |
| Visualization agent | chart selection, scientific plotting, figure validation | Matplotlib, Plotly, Seaborn; Figures4Papers skill | units, uncertainty, reproducibility, readability |

## Selection rules

- Framework candidates are alternatives, not a bundle to install.
- Keep the planner separate from the runtime when the framework already provides orchestration.
- Prefer native SQL/Postgres or existing search before introducing a new data service.
- Use a dedicated memory product only when application-owned persistence is insufficient.
- Use browser/computer tools only when APIs cannot satisfy the task and user authorization is clear.
- For every chosen dependency, record version, license, official source, last verification date, rationale, and exit path.

See `tools-registry/registry.yaml`, `research/tool-selection-policy.md`, and the specialist packs in `skills-library/`.