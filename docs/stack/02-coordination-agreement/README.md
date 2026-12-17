---
title: "02 — Coordination / Agreement"
layer_id: "02-coordination-agreement"
kind: primary
status: active
tags: [dice, stack, layer, ta1, coordination, consensus]
---

# 02 — Coordination / Agreement Layer (TA1)

**Stack position:** core self-organization layer between communication and state/context. **Primary DICE anchor:** TA1 peer-to-peer coordination for distributed planning and execution.

## Purpose

Enable a collective to decompose missions into tasks, allocate roles/tasks locally, coordinate collaboration/competition, fuse conflicting information robustly, replan under disruption, and adapt without a centralized planner or fixed workflow.

## Scope and non-goals

- **In scope:** distributed task graph/planning, role/task allocation mechanisms, local decision rules, consensus/context fusion under conflict, robustness to corrupted information, replanning/adaptation, mission complexity diagnostics.
- **Not in scope:** transport mechanics (`01`), memory/context storage (`03`), local inference control (`05`), simulation/evaluation harness (`07`).
- **Not mandated:** specific candidate approaches on slides (auctions, MARL, Byzantine consensus, game-theoretic mechanism design) are illustrative candidate directions, not required solutions (`§08`, `§09`).

## DICE mapping

| DICE requirement / concept | Source evidence | Role in this layer |
|---|---|---|
| Peer-to-peer coordination protocol for distributed mission decomposition into tasks | §08 slide 10; transcript `19:23–22:30` | Primary |
| Operate with only peer-to-peer interaction; local decisions under partial view/observability | §08 slide 10; §07; §03 | Primary (with `01`/`03`) |
| Adaptive to failures/compromises; prevent propagation of corrupted information | §08 slide 10; §07 slide 9 | Primary (containment with `06`) |
| Fault-tolerant consensus for resilient fusion of context under conflicting information and compromised agents | §07 slide 9; §03; §09 | Primary |
| Scalable + adaptable collective properties; coordination overhead must not erase multi-agent benefit | §03 slide 5; §05 slide 7; transcript `11:01–11:47` | Primary |
| Mission complexity metric beyond agent/interaction counts; task-graph properties | §05 slide 7; transcript `08:59–10:44`; §14 | Supporting requirement (metric ownership in `07`) |
| Candidate mechanisms: distributed auction/message passing, MARL, Byzantine FT consensus, game-theoretic mechanism design | §08 slide 10; §09 transcript `20:21–21:50`, `23:22–24:33` | Illustrative candidate baselines; not mandated |
| Emergent competition and collaboration among agents as TA1 design property; balance competition with mission alignment | §07 slide 9; §02 transcript `00:41–00:56`; §02 extraction open question | Primary design property |
| Not limited to ML-policy-based local rules; diverse scientific/analytic local-rule substrates allowed | Q10 | Primary scope statement |
| Non-orchestrating capability-state discovery/fusion (no central task assignment/hardcoded workflows) | Q31 | Primary scope signal |
| Blackbox newcomer agents can adapt to mechanism-design norms over time; what prevents gaming/exploiting mechanisms remains open | §09 slide 11; transcript `23:22–24:33` | Primary evidence/open question (with `05`/`06`) |
| Coordinated subtasking / self-selected subteams | Q98 | Primary scope signal |
| Limited scalability of decentralized coordination/consensus over simple missions (resource acquisition) | §09 slide 11; §05 | Evaluation caution |
| Per-TA phase evolution: mechanism design → scale mechanism + robust consensus; scale planning/adaptation/accelerate recovery | §15 slide 17 | Primary capability evolution (future phases) |
| Hybrid locally-centralized/globally-decentralized and central-auctioneer mechanism design | Q37, Q38 (boilerplate only) | Open/unresolved tension; do not treat as accepted |
| Centralized coordination complexity bottleneck | §05 slide 7 | Problem/driver; do not reintroduce monolithic centralized planner |

## Interfaces and dependencies

- **Below:** sparse messaging/discovery (`01`).
- **Lateral:** shared plan/context/evidence (`03`), heterogeneous agents/local adaptor (`04`), coordination↔controller contract (`05`), failure/adversary handling (`06`).
- **Above:** mission objective/use-case constraints (`08`); evaluation experiments/metrics (`07`); observability/provenance (`09`).

## Candidate package/feature types

- Distributed task-graph/planner and local decision model
- Role/task allocation or negotiation/mechanism package (e.g., auction/contract-net style as candidate)
- Fault-tolerant consensus / conflicting-information fusion package
- Shared-plan coordination interface with `03`
- Replanning/adaptation trigger service
- Task-graph/mission-complexity diagnostics
- Baseline implementations/evaluators for candidate coordination approaches (not commitments)

## Open questions / validation

- How is a mission formally decomposed into tasks/roles, and how is representation shared peer-to-peer?
- How are failures/compromises detected and corrupted information contained?
- What peer-to-peer interaction model (sparsity, latency, message semantics) is assumed?
- What makes a "complex mission" vs simple mission for scalability evaluation?
- Are local-centralized/hybrid or mechanism-design structures allowed? (Q37/Q38 unresolved)
- How should candidate mechanisms be compared/combined without overfitting to one?

## Related DICE sections

- §03, §05, §07, §08, §09, §12, §14, §15; Q&A: Q10, Q24, Q31, Q37, Q38, Q98, Q72/Q73 (with 01/03), Q30/Q61/Q64 (with 05/16), Q26/Q77 (with 07).

**DICE source links:** [§02 — Decentralized Artificial Intelligence through Controlled Emergence](<../../../dice-vault/DICE/02 Decentralized Artificial Intelligence through Controlled Emergence/Decentralized Artificial Intelligence through Controlled Emergence.md>) · [§03 — Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives](<../../../dice-vault/DICE/03 Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives/Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives.md>) · [§05 — Key Limitations of SOTA MAS for DoW Applications](<../../../dice-vault/DICE/05 Key Limitations of SOTA MAS for DoW Applications/Key Limitations of SOTA MAS for DoW Applications.md>) · [§07 — Decentralized Self-Organization and Local Control in AI Collectives](<../../../dice-vault/DICE/07 Decentralized Self-Organization and Local Control in AI Collectives/Decentralized Self-Organization and Local Control in AI Collectives.md>) · [§08 — TA1 - Self-Organization for Distributed Planning and Execution](<../../../dice-vault/DICE/08 TA1 - Self-Organization for Distributed Planning and Execution/TA1 - Self-Organization for Distributed Planning and Execution.md>) · [§09 — TA1 Basis of Confidence - Decentralized Decomposition of Complex Tasks](<../../../dice-vault/DICE/09 TA1 Basis of Confidence - Decentralized Decomposition of Complex Tasks/TA1 Basis of Confidence - Decentralized Decomposition of Complex Tasks.md>) · [§12 — TA1-TA2 Interdependence - Coordination Needs and Enables Control](<../../../dice-vault/DICE/12 TA1-TA2 Interdependence - Coordination Needs and Enables Control/TA1-TA2 Interdependence - Coordination Needs and Enables Control.md>) · [§14 — Notional Program Metrics](<../../../dice-vault/DICE/14 Notional Program Metrics/Notional Program Metrics.md>) · [§15 — Program Schedule](<../../../dice-vault/DICE/15 Program Schedule/Program Schedule.md>) · [Q&A Clarifications](<../../../dice-vault/DICE/Q&A Clarifications.md>)
