---
title: "05 — Local Control / Alignment"
layer_id: "05-local-control-alignment"
kind: primary
status: active
tags: [dice, stack, layer, ta2, control, alignment]
---

# 05 — Local Control / Alignment Layer (TA2)

**Stack position:** control layer wrapping agent execution and coupling to coordination through guarantees. **Primary DICE anchor:** TA2 local inference control for long-horizon role coherence and mission alignment.

## Purpose

Provide per-agent local inference control that keeps individual agents role-coherent and mission-aligned over long horizons under uncertainty and adversarial perturbation, balances constraint with cognitive agility, and exchanges expectations/guarantee contracts with coordination.

## Scope and non-goals

- **In scope:** local controller for a single agent; role coherence/alignment state; uncertainty/semantic entropy; context/memory control levers; open-weight steering and closed-model proxy/UQ approaches; interventions/fallback; guarantee-contract interface; representation/agent-modeling evidence; role evolution/refinement supporting approaches.
- **Not in scope:** global coordination protocol (`02`), model hosting (`04`), evaluation harness (`07`), adversary/failure containment policy (`06`).
- **Not mandated:** activation steering, hierarchical memory, uncertainty quantification, semantic entropy are candidate approaches, not fixed architecture (`§10`, `§11`).

## DICE mapping

| DICE requirement / concept | Source evidence | Role in this layer |
|---|---|---|
| Develop local controller for long time-horizon agent role coherence and mission alignment under uncertainty/adversarial perturbations | §10 slide 12; transcript `24:44–27:38` | Primary |
| Individual agent coherence over longer duration + collective mission alignment | §07 slide 9; §12 | Primary |
| Balance constraining behavior (alignment/coherence) with preserving cognitive agility/diverse novel courses of action | §10 slide 12; §12 | Primary |
| Support open-weight and closed models as first-class cases; model-agnostic local control contract | §10; Q69, Q95 | Primary |
| TA2 metrics: role coherence length in inference steps, attack strength, context inconsistency/incompleteness | §10 slide 12; §14 | Phenomenon definitions; measurement contract/harness in `07`; collection schemas in `09` |
| Candidate levers: activation steering in latent space, hierarchical memory/context engineering, uncertainty quantification/semantic entropy | §10 slide 12; §11 | Primary candidate components |
| Basis of confidence: Platonic representation hypothesis / cross-model representation alignment; role vectors, negation/reinforcement/subspace control; proxy control for closed models | §11 slide 13; transcript `27:46–29:28` | Primary evidence/open questions |
| Current methods assume single-request prompts, not multi-turn continuous control over long horizon | §11 slide 13 | Primary limitation/validation gap |
| Coordination ↔ controller coupling: coordination sets expectations/invariance properties; controller returns guarantee contract; jointly develop local adaptor | §12 slide 14; transcript `31:06–31:46` | Primary contract interface (with `02`; adaptor hosted in `04`) |
| Coordinate control with peer-agent monitoring/control; control serves coordination, constraint preserves agility | §12 | Primary/supporting |
| Controlled emergence = stochastic statistical guarantees, bounded role coherence/alignment, not deterministic single outcome | Q11 | Primary design constraint |
| Role discovery/realignment/refinement, peer consensus reputation in later phases | §15 schedule | Candidate future capability (with `02`) |
| Complementary representations; self-assessment about other agents' representations/uncertainties; learning about other agents/imitation | Q92, Q93 (follow-up), Q94 | Supporting scope; potential control/adaptation inputs |
| Fixed underlying models; learning via adaptor-controlled memory | Q95 | Primary constraint (with `03`/`04`) |
| Coherence degrades and performance variance rises rapidly under inter-agent interaction | §10 transcript `26:08–27:22` | Primary driver for controller/metrics (with `07`) |
| Role evolution/refinement and peer-consensus reputation in later phases | §15 slide 17 | Future-phase capability direction |
| Time horizon specified in inference steps, not clock time | Q50 | Primary metric/timebase |

## Interfaces and dependencies

- **Inputs:** agent/execution state and model access from `04`; context/memory from `03`; coordination expectations/control targets from `02`; mission objective/constraints from `08`.
- **Outputs:** interventions/fallbacks to `04`; guarantee contracts to `02`/`08`; coherence/alignment/uncertainty telemetry to `07`/`09`; failure signals to `06`.
- **Cross-layer:** controlled-emergence bounds with `06`; representation/agent-modeling evidence; evaluation of role coherence/diversity/novelty (`07`).

## Candidate package/feature types

- Role coherence / mission alignment state tracker
- Uncertainty / semantic-entropy / context-consistency monitor
- Open-weight latent/activation steering adapter
- Closed-model proxy/UQ monitor
- Intervention/fallback controller and lifecycle
- Memory/context strategy module (via `03`)
- Coordination guarantee-contract schema/interface
- Role-coherence/diversity/novelty benchmark harness
- Role evolution/refinement component (future-phase candidate)

## Open questions / validation

- What is the control interface and authority bounds between controller and agent/inference stack?
- How should behavior differ for open vs closed models; can proxy models transfer reliably?
- How are role coherence, diversity/creativity, and novelty defined and measured?
- How do control methods perform beyond single-request prompts in multi-turn long-horizon interaction?
- What are guarantee-contract semantics and invariance properties from coordination?
- How are multiple/conflicting roles handled?
- Fixed models vs fine-tuning/adaptation remains unresolved (`Q95` vs `Q24/Q25`).

## Related DICE sections

- §03, §06, §07, §10, §11, §12, §14, §15, §16; Q&A: Q11, Q24, Q25, Q50, Q64, Q65, Q69, Q92–Q95, Q30/Q61.

**DICE source links:** [§03 — Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives](<../../../dice-vault/DICE/03 Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives/Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives.md>) · [§06 — Controlled Emergence is Key to Mission-Aligned Scalable AI Collective](<../../../dice-vault/DICE/06 Controlled Emergence is Key to Mission-Aligned Scalable AI Collective/Controlled Emergence is Key to Mission-Aligned Scalable AI Collective.md>) · [§07 — Decentralized Self-Organization and Local Control in AI Collectives](<../../../dice-vault/DICE/07 Decentralized Self-Organization and Local Control in AI Collectives/Decentralized Self-Organization and Local Control in AI Collectives.md>) · [§10 — TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience](<../../../dice-vault/DICE/10 TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience/TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience.md>) · [§11 — TA2 Basis of Confidence - Activation Steering Reinforcing Role Improves Performance](<../../../dice-vault/DICE/11 TA2 Basis of Confidence - Activation Steering Reinforcing Role Improves Performance/TA2 Basis of Confidence - Activation Steering Reinforcing Role Improves Performance.md>) · [§12 — TA1-TA2 Interdependence - Coordination Needs and Enables Control](<../../../dice-vault/DICE/12 TA1-TA2 Interdependence - Coordination Needs and Enables Control/TA1-TA2 Interdependence - Coordination Needs and Enables Control.md>) · [§14 — Notional Program Metrics](<../../../dice-vault/DICE/14 Notional Program Metrics/Notional Program Metrics.md>) · [§15 — Program Schedule](<../../../dice-vault/DICE/15 Program Schedule/Program Schedule.md>) · [§16 — DICE Program](<../../../dice-vault/DICE/16 DICE Program/DICE Program.md>) · [Q&A Clarifications](<../../../dice-vault/DICE/Q&A Clarifications.md>)
