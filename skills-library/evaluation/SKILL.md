---
name: agent-evaluation
description: Design repeatable task, regression, retrieval, and safety evaluations for AI agents.
---
# Agent Evaluation Skill

1. Convert mission acceptance criteria into a versioned test dataset.
2. Include normal, edge, adversarial, and failure/recovery cases.
3. Validate structured outputs and tool contracts deterministically.
4. Measure task success, factuality, citation quality, latency, cost, and safety.
5. Use model-based judges only with calibrated rubrics and human spot checks.
6. Run regression comparisons after prompt, model, tool, or retrieval changes.
7. Save traces and explain failures; do not optimize a single aggregate score blindly.

Candidate tools: promptfoo for prompt/agent eval and red-team workflows; DeepEval for Python-oriented LLM metrics; Braintrust, Langfuse, or Arize Phoenix for datasets, traces, and experiments. Verify current product capabilities and licensing.