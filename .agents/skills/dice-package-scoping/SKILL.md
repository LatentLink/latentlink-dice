---
name: DICE Package Scoping
description: Turn a DICE problem candidate, requirement, or capability gap into small, independently testable packages or features with clear boundaries, interfaces, invariants, dependencies, and evaluation hooks. Use when decomposing work, avoiding a monolithic design, or preparing a package brief.
---

# DICE Package Scoping

DICE work should bias toward **small independent packages/features** that solve specific problems and can be verified on their own. This skill scopes work; it does not implement it.

## Read first

1. `AGENTS.md` — workspace rules and problem format.
2. Relevant DICE section note(s), `dice-vault/DICE/Q&A Clarifications.md`, and the problem candidate if one exists.
3. `references/package-brief-template.md` in this skill directory for the modularity checklist and output template.

## Workflow

1. **Anchor the scope.** Restate the problem candidate/requirement and its DICE anchor (TA/property/metric/failure mode). Separate needs from solution ideas.
2. **Define boundary around change.** Apply information-hiding thinking:
   - What design decision(s) is this package hiding from the rest of the system?
   - What must other packages rely on, and what must they not know?
   - Prefer high cohesion within a package and loose coupling between packages.
   - Do not decompose by arbitrary processing steps if likely-to-change decisions would be smeared across packages.
3. **Identify minimal contracts.** For each package, define:
   - responsibility and explicit non-goals
   - inputs/outputs/interface obligations and invariants
   - dependencies and assumed external guarantees
   - failure/error behaviour and observability hooks
   - DICE-specific assumptions that matter (heterogeneous TA3-provided agents, sparse comms, partial observability, open-weight vs closed-model access, controlled emergence bounds, evaluation constraints).
4. **Slice into independently testable units.** Produce the smallest useful packages that can be verified/validated independently or with a clearly bounded harness. Flag coupling that cannot be removed. Avoid bundling unrelated capabilities just because they appear on the same slide.
5. **Check traceability and feasibility.**
   - Every package traceable to a DICE requirement/problem candidate.
   - Interfaces do not leak internal design decisions.
   - External constraints/adversary assumptions and evaluation hooks are explicit.
   - Distinguish **verification** (did we build the package right vs its contract?) from **validation** (does it help meet the mission need?).
   - Note that decomposition can create unknowns/ignorance at boundaries; include tolerance/feedback questions where relevant.
6. **Produce package briefs** using the template in `references/package-brief-template.md`, plus a dependency/interface summary (avoid circular dependencies).

## Output format

```markdown
### Package: <name>
- **Problem / DICE anchor:** <problem candidate, TA/property/metric>
- **Responsibility:** <single cohesive responsibility>
- **Owned design decision(s):** <what this package hides>
- **Non-goals:** <explicit exclusions>
- **Interfaces / contracts:** <inputs, outputs, invariants>
- **Dependencies / assumptions:** <packages, external constraints, agent/communication assumptions>
- **Failure modes / adversary assumptions:** <relevant conditions>
- **Evaluation hooks:** <metrics/tests/acceptance criteria>
- **Open questions:** <...>
- **Traceability:** <sources>
```

## Guardrails

- Do not propose a monolithic architecture; prefer the smallest independently valuable packages.
- Do not choose implementation languages/libraries/mechanisms unless explicitly asked.
- Do not invent requirements; state assumptions and source traceability.
- Keep package contracts stable and internal decisions hidden; avoid crossing DICE boundaries without justification.
- Flag unresolved coupling or ownership rather than hiding it.
