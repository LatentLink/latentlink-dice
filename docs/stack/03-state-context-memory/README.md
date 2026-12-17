---
title: "03 — State / Context / Memory"
layer_id: "03-state-context-memory"
kind: primary
status: active
tags: [dice, stack, layer, state, context, memory]
---

# 03 — State / Context / Memory Layer

**Stack position:** shared/local information substrate between communication/coordination and agent execution/control. **Primary DICE anchor:** partial observability, no shared truth, shared plan/context, context inconsistency/incompleteness.

## Purpose

Represent and manage what agents observe, remember, share, and rely on: local memory/context, shared plan/context artifacts, observations/evidence, provenance/confidence, consistency/invalidation, and snapshot/rollback. DICE has **no global ledger or guaranteed shared world model**.

## Scope and non-goals

- **In scope:** per-agent memory/context; shared plan/context representation; observation/evidence records; provenance/confidence metadata; context consistency/incompleteness metrics; controlled memory; invalidation/versioning/rollback.
- **Not in scope:** network transport (`01`), planning/consensus policy (`02`), model weights/agent runtime (`04`), local controller interventions (`05`).
- **No single canonical ledger:** state is partial, local, and purpose-scoped; shared artifacts must coexist with partial observability and no shared truth.

## DICE mapping

| DICE requirement / concept | Source evidence | Role in this layer |
|---|---|---|
| Partial observability; only partially synchronized world models; bandwidth limits prevent a single shared world model; no shared truth | §03 slide 5; transcript `03:54–04:28`; Q73 | Primary |
| Shared Plan and Context exchanged between agents | §03 slide 5; §07 slide 9 | Primary |
| Context inconsistency and incompleteness as TA2 metrics/conditions | §10 slide 12 | Phenomenon definition/diagnostics; measurement contract owned by `07` |
| Memory/context design as local-control approach; hierarchical memory and context engineering (candidate) | §10 slide 12; §10 transcript `25:24–26:08` | Primary candidate component |
| Underlying models fixed; agents can learn via memory controlled by adaptor | Q95 | Primary constraint (with `04`/`05`) |
| Shared plan/context must support distributed planning and robust information fusion | §07; §08; Q31 | Supporting substrate for `02` |
| Provenance/confidence for conflicting information (benign vs malicious) | §03 slide 5; §05 slide 7; Q53 | Phenomenon/metadata owner here; audit store/conformance in `09`; fusion policy in `02`/`06` |
| No shared truth / local decisions based on local observation/world model | §03 slide 5; §07 | Primary boundary condition |
| Context/memory control vs fixed model tension | Q95 vs Q24/Q25 | Open unresolved tension |

## Interfaces and dependencies

- **Below/peer:** relies on communication (`01`); coordination (`02`) reads/writes shared plan/context; agent execution (`04`) and local control (`05`) read/contextualize memory and context.
- **Cross-layer:** evaluation measures context inconsistency/incompleteness (`07`); provenance/audit flows to `09`; integrity checks support `06`; resilience of context under attack.

## Candidate package/feature types

- Local memory/context store and controlled memory strategy
- Context assembler/compactor
- Shared plan/context schema and synchronization interface
- Observation/evidence record with provenance/confidence
- Context-consistency/incompleteness checker
- Snapshot/rollback/invalidation/versioning package

## Open questions / validation

- What counts as "context" to be fused, and what guarantees apply under conflicting/malicious input?
- How can shared plan/context be useful without a shared world model or shared truth?
- What memory/context operations should the adaptor be allowed to control?
- How is context inconsistency/incompleteness measured and detected?
- How is stale/contaminated context invalidated without centralized coordination?
- What is the boundary between adaptor-controlled memory (`Q95`) and permitted fine-tuning/adaptation (`Q24/Q25` unresolved)?

## Related DICE sections

- §03, §05, §07, §10, §11; Q&A: Q31, Q53, Q72, Q73, Q92–Q95, Q50 (time horizon), Q11 (shared/controlled emergence).

**DICE source links:** [§03 — Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives](<../../../dice-vault/DICE/03 Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives/Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives.md>) · [§05 — Key Limitations of SOTA MAS for DoW Applications](<../../../dice-vault/DICE/05 Key Limitations of SOTA MAS for DoW Applications/Key Limitations of SOTA MAS for DoW Applications.md>) · [§07 — Decentralized Self-Organization and Local Control in AI Collectives](<../../../dice-vault/DICE/07 Decentralized Self-Organization and Local Control in AI Collectives/Decentralized Self-Organization and Local Control in AI Collectives.md>) · [§08 — TA1 - Self-Organization for Distributed Planning and Execution](<../../../dice-vault/DICE/08 TA1 - Self-Organization for Distributed Planning and Execution/TA1 - Self-Organization for Distributed Planning and Execution.md>) · [§10 — TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience](<../../../dice-vault/DICE/10 TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience/TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience.md>) · [§11 — TA2 Basis of Confidence - Activation Steering Reinforcing Role Improves Performance](<../../../dice-vault/DICE/11 TA2 Basis of Confidence - Activation Steering Reinforcing Role Improves Performance/TA2 Basis of Confidence - Activation Steering Reinforcing Role Improves Performance.md>) · [Q&A Clarifications](<../../../dice-vault/DICE/Q&A Clarifications.md>)
