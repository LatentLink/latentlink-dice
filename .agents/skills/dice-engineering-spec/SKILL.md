---
name: DICE Engineering Spec
description: Write or review a minimal, traceable engineering specification for a DICE problem/package. Use when turning a package brief or problem candidate into requirements, interface contracts, failure assumptions, evaluation hooks, and verification/validation criteria.
---

# DICE Engineering Spec

Produce a **minimal, package-scoped engineering spec** grounded in the DICE vault. Prefer clear contracts and verifiable requirements over architecture or implementation choices.

## Read first

1. `AGENTS.md` — evidence rules and scope.
2. The problem candidate, package brief, and relevant DICE section(s)/Q&A clarifications.
3. `references/spec-template-and-requirements-checklist.md` in this skill directory.

## Workflow

1. **Establish scope and context.**
   - State the package/problem and its DICE anchor (TA, property, metric, failure mode).
   - Write a concise operational concept only from source-backed DICE constraints (e.g., human mission assignment, autonomous execution, heterogeneous TA3-provided agents, sparse comms, partial observability, simulation-only evaluation, controlled emergence bounds).
   - List explicit non-goals and assumptions.
2. **Separate needs from requirements.**
   - Needs = what the mission/DICE property requires.
   - Requirements = what this package must do/be to satisfy a need.
   - Avoid turning slide candidate approaches or unvalidated designs into requirements.
3. **Write requirement statements.** Use the INCOSE/ISO 29148-inspired qualities in the checklist:
   - necessary, appropriate, unambiguous, complete, singular, feasible, verifiable, correct, conforming.
   - Prefer a clear pattern such as: `When <condition>, the <entity> shall <observable behavior> <constraint>.`
   - For each requirement record: ID, statement, rationale, source trace (section/slide/timestamp/Q#), verification method (test/analysis/inspection/demonstration), status/assumption.
   - Replace vague terms ("fast", "robust", "adaptive", "controlled", "scalable") with defined measures or mark them as open questions.
4. **Define interfaces and contracts.**
   - Inputs, outputs, invariants, error/failure behaviour, observability/audit hooks.
   - Dependencies and external assumptions; open-weight vs closed-model access constraints; adaptor/heterogeneity assumptions as applicable.
5. **Include failure, evaluation, verification, and validation.**
   - Reference the adversary/failure assumptions and resilience level(s) relevant to this package.
   - Define evaluation hooks/metrics and acceptance criteria; note notional metrics and phase-dependent conditions.
   - Distinguish **verification** (meets specified requirements/contract) from **validation** (contributes to mission need in intended simulated context).
6. **Quality-check the set.**
   - Requirements complete/consistent/traceable; no conflicts/duplicates; no unsupported requirements.
   - Unknowns, BAA-dependent items, and unresolved Q&A tensions are listed, not hidden.
   - The spec remains package-sized; do not silently expand to a monolithic system spec.

## Output format

Use the structure in `references/spec-template-and-requirements-checklist.md` (Scope, Operational Context, Requirements, Interfaces/Contracts, Failure/Adversary Assumptions, Evaluation/Metrics, Verification & Validation, Risks/Open Questions, Traceability).

## Guardrails

- Do not invent DICE requirements or numeric thresholds; label proposals as proposals.
- Do not prescribe implementation/architecture unless explicitly requested; state constraints, behaviours, and contracts.
- Mark notional metrics, ASR/source uncertainty, and BAA-superseded details appropriately.
- Keep source traceability on every requirement; remove ungrounded "nice to have" items.
