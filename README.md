<p align="center">
  <img src="https://raw.githubusercontent.com/satori-44/universal-agent-blueprint/main/.github/banner.jpg" alt="universal-agent-blueprint banner" width="100%" />
</p>

# Universal Agent Blueprint (UAB)

A technology-agnostic blueprint for designing, building, evaluating, and integrating task-focused AI agents.

UAB is a **build system and reusable skill for coding agents**. Give it to a coding agent to create a standalone agent or integrate one into an existing application. It teaches the builder to inspect the task and project, select a minimal compatible stack, implement the full agent lifecycle, and verify the result.

## What UAB provides

- A portable agent architecture and explicit contracts.
- A complete agentic execution loop, planning, tools, skills, memory, and retrieval.
- Mandatory first-principles thinking across every agent role, with evidence-based decisions and role-specific evaluation.
- Isolated agent workspaces and knowledge boundaries.
- Configurable autonomy, permissions, and human approval.
- A progressive-disclosure skill for coding agents.
- A curated, evidence-aware catalogue of frameworks, tools, protocols, and specialist skills.
- Separate workflows for greenfield creation and brownfield integration.
- Evaluation, security, observability, deployment, and maintenance guidance.

## Start here

1. Read [the build skill](skill/SKILL.md).
2. Read [the universal specification](specifications/universal-agent-spec.md).
3. Choose [standalone creation](docs/creating-agents.md) or [existing-project integration](docs/integrating-agents.md).
4. Use [the tool-selection policy](research/tool-selection-policy.md) and [tool registry](tools-registry/registry.yaml).
5. Validate against [the implementation checklist](docs/implementation-checklist.md).

## Core principles

- **Technology-agnostic:** no framework, model provider, database, or cloud vendor is mandatory.
- **Capability-first:** select tools only after defining the agent's job and constraints.
- **Project-aware:** inspect and reuse existing infrastructure before adding dependencies.
- **Complete, not ceremonial:** deliver a working vertical slice, tests, docs, and run instructions.
- **Least privilege:** tools and autonomy are constrained by explicit policy.
- **Evidence-aware:** catalogue entries are candidates, not endorsements; verify current versions, licensing, maintenance, and security before adoption.

## Repository map

| Path | Purpose |
|---|---|
| `skill/` | Coding-agent entry point and progressive-disclosure references |
| `specifications/` | Normative architecture and contracts |
| `skills-library/` | Reusable specialist skill packs |
| `tools-registry/` | Tool catalogue, selection and verification metadata |
| `research/` | Research policy, evaluation rubric and compatibility guidance |
| `templates/` | Agent configuration and project scaffolds |
| `examples/` | Illustrative agent profiles |
| `docs/` | Build, integration, testing and operations guides |
| `tests/` | Blueprint consistency checks |

## Status

This repository establishes the initial blueprint and research-backed catalogue structure. Tool entries are starting candidates and must be re-verified at implementation time. See [research status](research/README.md).

## Contributing

Propose changes with evidence, update the relevant contract and registry metadata, and add validation where practical. See [CONTRIBUTING.md](CONTRIBUTING.md).
