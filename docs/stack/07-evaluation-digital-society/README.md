---
title: "07 — Evaluation / Digital Society"
layer_id: "07-evaluation-digital-society"
kind: primary/vertical
status: active
tags: [dice, stack, layer, ta3, evaluation, simulation, metrics]
---

# 07 — Evaluation / Digital Society Layer (TA3)

**Stack position:** cross-cutting evaluation/simulation layer serving all technical layers. **Primary DICE anchor:** TA3 Testing and Evaluation – Digital Society of Agents, experiments, metrics, open evaluation.

## Purpose

Provide the simulation environment, scenarios, perturbation/attack injection, metrics, and experiment contracts that measure whether a collective is scalable, adaptable, resilient, and operationally credible, while keeping ground truth separate and evaluation reproducible/open.

## Scope and non-goals

- **In scope:** open-ended scalable simulation of physical/social/cyber reasoning scenarios; long-horizon missions; scenario design for distributed evidence gathering/ambiguous-contradictory evidence; eliciting collaboration/competition/collusion; experiment 1–3 harnesses; perturbation/adversary/failure injection; metric definitions/collection; baselines; open evaluation/public framework; reproducibility; phase/gate expectations.
- **Not in scope:** agent/model implementation (`04`), control algorithms (`05`), coordination protocols (`02`), mission command (`08`).
- **Scope boundary:** simulation-only; physical platforms, real-world experiments, hardware acquisition out of scope (`Q8`, `Q17`, `Q32`); coarse-grained simulation acceptable (`§13`).

## DICE mapping

| DICE requirement / concept | Source evidence | Role in this layer |
|---|---|---|
| Open-ended world simulation, several agents, long-horizon missions; coarse-grained acceptable; physical + social + cyber domains | §13 slide 15; §14 slide 16; transcript `31:54–36:20` | Primary |
| Scenarios require distributed information gathering/reasoning; integrate ambiguous/contradictory evidence rather than amplifying shared priors; elicit collaboration/competition/collusion | §13 slide 15 | Primary scenario requirement |
| Experiment 1 scalability (many agents/interactions; MSR; peer coordination vs centralized orchestrator) | §13 slide 15 | Primary experiment contract |
| Experiment 2 adaptability (failures/compromises/rogue; time to recover original MSR **and post-adaptation performance**; peer consensus vs centralized) | §13 slide 15; transcript `33:06–34:31` | Primary experiment contract |
| Experiment 3 resilience (direct adversarial attack; misleading/conflicting info injection; role coherence length in inference steps; controller vs base agents) | §13 slide 15 | Primary experiment contract |
| Metrics: MSR, time to recover to original MSR, role coherence length in inference steps, # agents/interactions/failures/compromises, mission complexity beyond counts | §08, §10, §13, §14 | **Measurement contract/harness/experiment ownership**; phenomenon constructs owned by `02`/`03`/`05`/`06`; schemas in `09` |
| Notional targets by phase: 500→5K→100K agents; 5K→50K→1M interactions; 20% benign→20% Byzantine→33%; recovery O(N²)→O(N log N)→O(N); role coherence 1K→1K adv→10K adv; domains Physical+Social→+Cyber | §14 slide 16; transcript `34:39–37:29` | Primary notional evaluation targets (explicitly notional/TA3-revisable) |
| Perturbation/failure/compromise/rogue/adversarial attack/misleading-conflicting information injection; network perturbations/environment noise | §13 slide 15; transcript `33:06–34:31` | Primary injection harness (with `06`) |
| Baselines: centralized state-of-the-art MAS baseline, team-vs-team competitions, controller vs base agents | §13; §15 schedule; transcript `38:30–39:26` | Primary baseline/comparison harness |
| Open evaluation: TA3 releases evaluation framework publicly; leaderboard/reproducibility | §15 slide 17; transcript `39:26–40:05` | Primary openness/reproducibility requirement |
| Common simulation environment developed/managed by TA3 performer(s), open-source tools encouraged | Q5, Q91 | Primary environment ownership/semantics; `00` supplies scheduler/compute |
| Evaluation must include both structured/workflow tasks and unstructured/evolving tasks | §05 extraction; §05 transcript `10:54–11:47` | Primary evaluation condition |
| Distinguish autonomous drift from human-influenced/prompted behavior (15.3% vs 54.8% temporal fingerprinting) | §06 slide 8; §06 extraction open question | Primary measurement/validity concern |
| Existing simulation environments support ~2,000–5,000 agents vs 100K target | §13 transcript `31:54–33:06` | Supporting SOTA baseline/scale gap |
| Per-TA phase capability content (TA3 Phase 3 cyberphysical simulation; simulation releases) | §15 slide 17 | Primary experiment/domain evolution |
| Team-vs-team evaluation semantics (zero-sum vs both achieving objective) | Q60 (BAA-deferred) | Open evaluation-design question |
| Ground-truth isolation, simulation fidelity, reproducibility, deterministic scale | `[vault engineering-extraction synthesis; open question, not slide claim]` | Open evaluation-platform questions (see below) |
| Phase 1 benign decentralization vs Phase 2 adversarial robustness focus | Q26 | Primary phase evaluation condition |
| Agent counts correspond to formal evaluation settings per phase | Q77 | Primary scale definition |
| DoW-relevant use cases; TA3 approach general but implemented via use cases; could simulate human agents; planning+execution; abstract sensors/actuators | Q34, Q55, Q36, Q108, Q114, Q85 | Primary scenario/domain requirements |
| Evaluation evaluates controlled emergence via structured metric-driven process/measurable outcomes | Q4 | Primary evaluation approach |
| Mission complexity metric beyond agent/interaction count; task graph features | §05 slide 7; transcript `08:59–10:24`; §14 | Primary open question/metric |
| Ground-truth isolation, simulation fidelity, reproducibility, deterministic scale | §13 open questions; §15 open evaluation | Primary evaluation-platform concern |

## Interfaces and dependencies

- **Below:** scalable simulation/runtime/compute (`00`); messaging/topology (`01`); state/context/evidence (`03`).
- **Lateral:** tests coordination (`02`), agent adapters/modalities (`04`), local control/role coherence (`05`), resilience/adversary injection (`06`).
- **Above:** mission/use-case selection (`08`); observability/telemetry/reproducibility (`09`).
- **Evaluation artifacts:** metric/event schemas shared with `09`; ground truth held separately from agent-visible state.

## Candidate package/feature types

- Simulation runtime and physical/social/cyber domain adapters
- Scenario/mission schema and generator (including ambiguous/conflicting evidence scenarios)
- Perturbation/failure/attack injection harness
- Experiment runners/contracts for Experiments 1–3
- Metric collectors/definitions (MSR, recovery time, role coherence, mission complexity, emergent teaming/adaptation novelty)
- Baseline/control suite and comparison harness
- Open evaluation framework/leaderboard/reproducibility packaging
- Ground-truth isolation and run-validity audit

## Open questions / validation

- What simulation architecture scales to 100,000 agents while preserving determinism/reproducibility?
- How are physical/social/cyber domain models and scenario validity defined?
- How are mission success/recovery/mission complexity metrics precisely defined and compared across teams?
- How are ambiguous/contradictory-evidence scenarios generated/validated, and how is collusion elicited/detected?
- How is ground truth kept separate from agent-visible state?
- What are the exact open-evaluation/leaderboard and simulation-release contracts?
- Which metrics remain notional pending TA3 use cases?

## Related DICE sections

- §05, §08, §10, §13, §14, §15, §16; Q&A: Q4, Q5, Q8, Q17, Q26, Q32, Q34, Q36, Q55, Q77, Q85, Q91, Q108, Q114.

**DICE source links:** [§05 — Key Limitations of SOTA MAS for DoW Applications](<../../../dice-vault/DICE/05 Key Limitations of SOTA MAS for DoW Applications/Key Limitations of SOTA MAS for DoW Applications.md>) · [§06 — Controlled Emergence is Key to Mission-Aligned Scalable AI Collective](<../../../dice-vault/DICE/06 Controlled Emergence is Key to Mission-Aligned Scalable AI Collective/Controlled Emergence is Key to Mission-Aligned Scalable AI Collective.md>) · [§08 — TA1 - Self-Organization for Distributed Planning and Execution](<../../../dice-vault/DICE/08 TA1 - Self-Organization for Distributed Planning and Execution/TA1 - Self-Organization for Distributed Planning and Execution.md>) · [§10 — TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience](<../../../dice-vault/DICE/10 TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience/TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience.md>) · [§13 — TA3 - Testing and Evaluation - Digital Society of Agents](<../../../dice-vault/DICE/13 TA3 - Testing and Evaluation - Digital Society of Agents/TA3 - Testing and Evaluation - Digital Society of Agents.md>) · [§14 — Notional Program Metrics](<../../../dice-vault/DICE/14 Notional Program Metrics/Notional Program Metrics.md>) · [§15 — Program Schedule](<../../../dice-vault/DICE/15 Program Schedule/Program Schedule.md>) · [§16 — DICE Program](<../../../dice-vault/DICE/16 DICE Program/DICE Program.md>) · [Q&A Clarifications](<../../../dice-vault/DICE/Q&A Clarifications.md>)
