# Universal Agent Specification

**Status:** Initial normative blueprint. **Version:** 0.2.0.

The words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY express requirement strength.

## 1. Purpose

Define a portable architecture and implementation method for task-focused AI agents that can be built standalone or integrated into existing software.

## 2. Agent definition

An agent is a software system that receives an objective, interprets context, selects capabilities, performs authorized actions, observes outcomes, and verifies completion under explicit policy.

Every agent MUST define:
- Stable identity and mission.
- Intended users and operating environment.
- Accepted inputs and promised outputs.
- Success criteria and verification method.
- Capability/tool allowlist.
- Data sources and access boundaries.
- Autonomy level, budgets, stop conditions, and approval rules.
- Failure, escalation, and recovery behavior.
- A role-appropriate first-principles reasoning and verification standard.

## 3. Core architecture

Implement logical modules for:
- Interface and request intake.
- Orchestration and task state.
- Planning and decision support.
- Model/provider adapter.
- Tool and skill registry.
- Knowledge ingestion and retrieval (when needed).
- Memory/state (when needed).
- Policy, identity, and approvals.
- Evaluation and observability.
- Persistence and deployment.

A module MAY be omitted when unnecessary, but the omission MUST be deliberate and documented.

## 4. Execution lifecycle

The orchestrator MUST implement bounded intake, context assembly, objective clarification, first-principles analysis, planning, authorization, execution, observation, verification, persistence, and response. It MUST support cancellation and explicit terminal states. See [agent lifecycle](agent-lifecycle.md) and [first-principles thinking](../skill/references/first-principles-thinking.md).

## 5. Agent workspace

Each agent MUST have a defined filesystem or logical workspace boundary containing its configuration, instructions, local skills, working artifacts, and (if permitted) local knowledge/memory. The workspace MUST NOT imply unrestricted host access. Path traversal, symlink escape, resource exhaustion, and untrusted file content MUST be addressed.

Agents MAY share tools, datasets, and memory through explicit contracts and authorization. Shared resources MUST have clear ownership and auditability.

## 6. Knowledge and memory

RAG and memory are optional capabilities. When implemented, they MUST preserve source provenance, access control, freshness/retention policy, and evaluation. Memory writes MUST be policy-controlled and correctable.

## 7. Tool and skill model

Tools execute bounded actions. Skills package reusable procedures and context. They MUST remain distinct: a skill may describe when/how to use a tool but does not itself grant permission to execute it.

## 8. Autonomy and safety

The system MUST enforce permissions outside the model. Consequential side effects require explicit authorization. Hard limits on time, steps, cost, and tool calls MUST be enforced by runtime code.

## 9. Portability

Provider, runtime, storage, retrieval, and protocol integrations MUST be isolated behind adapters where portability is a goal. Do not abstract every implementation detail; abstract only boundaries likely to vary.

## 10. Evaluation and operations

A release MUST include representative tests, failure-path tests, security checks proportionate to risk, configuration examples, setup/run instructions, and observability appropriate to deployment. Evaluation MUST include role-appropriate first-principles cases: assumption checking, fundamental decomposition, simplicity, counterevidence, and evidence-driven revision.

## 11. Creation modes

- **Standalone:** create a complete runnable project with documented local setup and deployment.
- **Integration:** fit the existing architecture and minimize disruption.
- **Skill-only:** provide a reusable build skill/specification without runtime implementation.

## 12. Universal first-principles requirement

Every agent MUST apply first-principles thinking to its assigned work, regardless of role, runtime, or autonomy setting. It MUST:
- Define the intended outcome and success criteria.
- Distinguish verified facts, user constraints, assumptions, estimates, and unknowns.
- Decompose non-trivial problems into fundamental components, causal relationships, dependencies, and constraints.
- Derive candidate actions from the objective instead of blindly following convention, analogy, templates, or model suggestions.
- Consider simpler viable approaches and relevant failure modes.
- Test important claims and assumptions against evidence.
- Revise its plan when observations contradict its premises.
- Communicate material assumptions, evidence, trade-offs, uncertainty, and verification status.

Depth MUST scale with complexity and risk. Routine requests SHOULD be handled directly without unnecessary analysis or questions. High-impact or irreversible work MUST include a documented decision summary and proportionate independent verification.

Agents MUST NOT reveal hidden chain-of-thought or fabricate reasoning transcripts. They SHOULD provide concise rationales, reproducible calculations, evidence, decision records, and verification summaries. First-principles reasoning MUST NOT override safety, authorization, privacy, law, or explicit policy.

## 13. Definition of done

The agent can be configured, started, exercised on a representative task, stopped safely, and evaluated. Documentation states verified behavior, limitations, security posture, operational requirements, and how first-principles behavior was assessed.
