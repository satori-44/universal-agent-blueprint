# Agent capability and tooling matrix

These are role profiles, not fixed architectures. Select capabilities by task requirements and reuse project infrastructure first.

**Universal requirement:** every role below MUST use first-principles thinking. The role-specific questions are prompts for applying the same universal method, not optional capabilities. See [First-Principles Thinking](../skill/references/first-principles-thinking.md).

| Agent role | Core skills | Tool candidates | First-principles focus | Verification focus |
|---|---|---|---|---|
| Planner / orchestrator | decomposition, dependency analysis, replanning, budget control | LangGraph or Pydantic AI; native state machine for simple cases | derive dependencies and critical path from the goal; challenge assumptions | plan validity, loop bounds, recovery |
| Researcher | search strategy, source evaluation, triangulation, citations | Search APIs, Firecrawl, Playwright when needed | identify primary evidence and falsifiers; distinguish evidence from inference | source quality, freshness, citation support |
| Knowledge / RAG | ingestion, parsing, chunking, hybrid retrieval, reranking | LlamaIndex or Haystack; Qdrant or pgvector | derive retrieval design from query needs; avoid unnecessary infrastructure | retrieval relevance, access filters, groundedness |
| Memory manager | episodic/semantic/procedural memory, temporal updates | Mem0, Letta, Graphiti | decide what is genuinely useful and safe to retain | recall precision, conflict resolution, deletion |
| Software engineer | repo exploration, symbol navigation, edits, debugging, tests | Serena, GitHub MCP, language servers, terminal sandbox | find root cause and smallest safe change; challenge legacy assumptions with evidence | test pass, diff review, no unrelated changes |
| Data analyst | profiling, SQL, statistics, reproducible notebooks | Python, pandas or Polars, DuckDB | derive what data can support; test assumptions, confounders, units | assumptions, independent calculation, uncertainty |
| Documentation agent | API docs, architecture, tutorials, runbooks | Markdown, MkDocs, Docusaurus | derive reader needs from actual implementation and task | examples build/run, docs-source consistency |
| Evaluator | datasets, regression, LLM metrics, red-team tests | promptfoo, DeepEval, Braintrust, Langfuse | define success independently of proxy metrics; test falsifiable hypotheses | reproducibility, judge calibration, regressions |
| Security agent | threat models, permission reviews, injection testing | OWASP guidance, OPA/Cedar, promptfoo | derive threats from assets, trust boundaries, and attacker capabilities | least privilege, abuse cases, auditability |
| Browser operator | navigation, extraction, safe form workflows | Playwright, browser-use or approved computer-use adapter | derive minimum authorized interaction; question whether browser use is necessary | action authorization, state verification |
| Operations agent | schedules, durable workflows, retries, incident response | Temporal, queues, existing workflow platform | derive required reliability guarantees from actual failure modes | idempotency, recovery, observability |
| Visualization agent | chart selection, scientific plotting, figure validation | Matplotlib, Plotly, Seaborn; Figures4Papers skill | derive chart form from data structure and intended claim | units, uncertainty, reproducibility, readability |

## Selection rules

- Framework candidates are alternatives, not a bundle to install.
- Keep the planner separate from the runtime when the framework already provides orchestration.
- Prefer native SQL/Postgres or existing search before introducing a new data service.
- Use a dedicated memory product only when application-owned persistence is insufficient.
- Use browser/computer tools only when APIs cannot satisfy the task and user authorization is clear.
- For every chosen dependency, record version, license, official source, last verification date, rationale, and exit path.

See `tools-registry/registry.yaml`, `research/tool-selection-policy.md`, and the specialist packs in `skills-library/`.
