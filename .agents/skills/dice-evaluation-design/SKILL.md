---
name: DICE Evaluation Design
description: Design or review evaluation plans, metrics, scenarios, and acceptance criteria for DICE problems and packages aligned with TA3 experiments, metrics, and Q&A constraints. Use when defining how a capability will be tested, measured, or compared.
---

# DICE Evaluation Design

Produce evaluation plans that are **measurable, valid, and grounded in DICE's TA3/metrics constraints** and Q&A clarifications.

## Read first

1. `AGENTS.md` and `dice-vault/DICE/Q&A Clarifications.md`.
2. Relevant section notes, especially 13 (TA3), 14 (metrics), 03/05/06/07 (properties/failures/emergence), 10/11 (TA2 metrics), 08 (TA1 metrics).
3. `references/ta3-evaluation-template.md` in this skill directory.

## Workflow

1. **Anchor the evaluation.** State the capability/problem and the DICE property/TA/metric it is meant to advance. Separate the claim being tested from the metric.
2. **Define constructs operationally.** For each metric:
   - precise definition, unit, timebase, population/condition
   - how observed/logged/calculated
   - baseline/comparator
   - what would count as success/failure or inconclusive
   - known validity threats (gaming, shared-prior amplification, ground-truth leakage, simulation fidelity limits)
3. **Map to TA3 experiment patterns** as applicable:
   - **Scalability:** many agents/ interactions; MSR; mission complexity beyond counts
   - **Adaptability:** failures, compromises, rogue agents; time to recover to original MSR and post-adaptation performance
   - **Resilience:** direct adversarial attack; misleading/conflicting information; role coherence length in inference steps
4. **Specify conditions and perturbations.** Include:
   - benign and adversarial phases/regimes, noting Phase 1 vs Phase 2 focus
   - sparse communication, partial observability, degraded/comms-denied conditions
   - attack focus on local models/information, not underlying network infrastructure
   - scenario domains (physical/social/cyber) and DoW-relevant use case constraints
   - simulation-only and abstract sensors/actuators constraints
   - scale targets/formal evaluation settings and notional status
5. **Specify baselines and controls.** Centralized orchestration baseline, single-agent/no-control/ablated layers as appropriate, failure/attack injection controls, causal controls where applicable, reproducibility (seeds/artifacts/config).
6. **Design measurement protocol.** Data collection, logs, privacy/ground truth separation, confidence/uncertainty reporting, run validity checks, decision criteria, and analysis plan.
7. **Report gaps.** Note missing metric definitions, notional assumptions to confirm, BAA-dependent items, and evaluation feasibility/scale risks.

## Output format

```markdown
## Evaluation plan — <capability/problem>

- **DICE anchor / claims:** ...
- **Experiment(s):** scalability / adaptability / resilience / other
- **Conditions & perturbations:** ...
- **Metrics:** table of definition, unit, timebase, collection, criterion
- **Baselines / controls:** ...
- **Scenarios & simulation constraints:** ...
- **Validity threats & mitigations:** ...
- **Open questions / dependencies:** ...
```

## Guardrails

- Do not treat notional metrics as fixed requirements; label them notional and note TA3/use-case dependence.
- Do not assume physical platforms, real-world experiments, GFE compute, or high-fidelity physics.
- Do not average away ambiguous/conflicting evidence or rely on shared-prior amplification.
- Prefer observable outcome metrics over proxy metrics; state assumptions when proxies are unavoidable.
- Do not invent numeric thresholds absent from the vault; mark proposed thresholds as proposals.
