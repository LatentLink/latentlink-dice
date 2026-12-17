---
title: "06 — Resilience / Trust / Controlled Emergence"
layer_id: "06-resilience-trust-controlled-emergence"
kind: primary/vertical
status: active
tags: [dice, stack, layer, resilience, adversary, controlled-emergence]
---

# 06 — Resilience / Trust / Controlled Emergence Layer

**Stack position:** cross-cutting layer spanning all technical layers. **Primary DICE anchor:** failure/adversary model, resilience at all levels, controlled emergence/bounded coherence.

## Purpose

Keep the collective robust to failures, compromises, rogue behavior, broken links, and benign or malicious conflicting information; maintain resilience at policy, substrate, and instrumentation levels; monitor and bound emergent behavior so it stays mission-aligned and coherent.

## Scope and non-goals

- **In scope:** failure/compromise/rogue detection; containment/quarantine/recovery hooks; integrity/provenance checks on local information; conflicting-information guards; drift/entropy/emergence monitoring; controlled-emergence bounds; assurance evidence/alignment; phase-relevant resilience expectations.
- **Not in scope:** transport implementation (`01`), coordination/planning logic (`02`), local controller design (`05`), evaluation scenario implementation (`07`).
- **Scope boundary:** DICE adversarial focus is on attacks targeting **local models and information they receive, not network infrastructure** (`Q53`).

## DICE mapping

| DICE requirement / concept | Source evidence | Role in this layer |
|---|---|---|
| Failure conditions: Failure, Compromised, Rogue, Conflicting Information (benign/malicious), Broken Link, agent drop-offs, adversarial attacks | §03 slide 5; transcript `04:43–05:16` | Primary |
| Compromise of one agent cascades/infects entire MAS; larger MAS spreads faster | §05 slide 7; transcript `11:47–12:05` | Primary |
| Isolated self-evolving collectives: alignment drift, coherence loss, misaligned emergent behaviors, entropy increase, leakage/API keys | §06 slide 8; transcript `13:11–16:05` | Primary |
| Controlled emergence = stochastic convergence/statistical guarantees; maintain mission alignment and role coherence within bounds, not forced single outcome | Q11 | Primary design bound (with `05`) |
| Resilience in scope at policy, substrate, and instrumentation levels | Q13 | Primary resilience framework |
| Adversarial models focus on manipulating information and behavior; proposals state assumptions/attack models | Q15, Q28, Q80 | Primary assumption/scope |
| Attack focus on local models and information received, not network infrastructure | Q53 | Primary boundary |
| External control / dampen incoherence / constrain emergent misbehavior and leakage; periodic entropy release vs external controllers | §06 slide 8; transcript `15:46–16:05` | Primary |
| Intra-collective governance / authority boundaries / trust lineage / recovery (Q27/Q93 main; Q14/Q29 deferred/boilerplate) | Q27, Q93, Q14, Q29; §12 transcript `30:18–31:06` | Provisional supporting/trust-lineage & revocation ownership; open pending BAA; authority delegation overlaps `02`/`08` |
| Remote attestation protocols in scope? (boilerplate-only answer) | Q49 | Candidate verification/assurance consideration; open |
| Failure/compromise injection and propagation evaluation; resilience metrics/targets | §13 slide 15; §14 slide 16; §05 | Primary requirements (evaluation in `07`) |
| Assurance alignment with existing frameworks (e.g., NIST AI RMF/Zero Trust examples) anticipated | Q6 | Supporting assurance alignment |
| Trust lineage/revocation and recoverability when local agents unreliable/misaligned (Q27 BAA-deferred) | Q27 | Provisional trust-lineage ownership; open pending BAA |
| Phase 1 benign decentralization; Phase 2 adversarial robustness main focus | Q26 | Cooperative constraint with `07` |
| Peer agents may monitor/control other agents; trust assumptions open | §12 transcript `30:18–31:06` | Supporting monitoring/containment concept |
| Comms-degraded/denied environments and sparse communication | Q97, Q72; §03 | Supporting failure condition (with `01`/`03`) |

## Interfaces and dependencies

- **Across all layers:** consumes state/event signals from `01`–`05`, `08`, `09`; feeds containment/recovery actions into `02`/`05`/`04`; receives perturbations from `07`.
- **With evaluation:** failure/adversary injection and resilience experiments are implemented in `07`; targets/metrics in `14`.
- **With governance:** assurance, safety/control bounds, intervention expectations with `08`; audit evidence via `09`.

## Candidate package/feature types

- Failure/compromise/rogue detector
- Containment/quarantine/recovery hooks
- Local-information integrity and provenance checker
- Conflicting-information fusion guard (supporting `02`/`03`)
- Emergence/drift/entropy monitor
- Controlled-emergence bounds/safety/assurance evaluator
- Incident/assurance evidence recorder

## Open questions / validation

- What specific adversarial models/attack capabilities are assumed? (many Q&A answers defer to BAA)
- How are compromised/rogue agents detected and contained without relying on network-infrastructure assumptions?
- What entropy/incoherence metric predicts drift and mission non-alignment?
- What containment/isolation properties stop compromise propagation?
- How do policy/substrate/instrumentation-level resilience requirements map to concrete interfaces?
- What are the authority/oversight expectations for intervention or quarantine?

## Related DICE sections

- §03, §05, §06, §07, §08, §12, §13, §14, §15; Q&A: Q6, Q11, Q13, Q15, Q26, Q28, Q53, Q72, Q73, Q97, Q80, Q97.

**DICE source links:** [§03 — Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives](<../../../dice-vault/DICE/03 Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives/Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives.md>) · [§05 — Key Limitations of SOTA MAS for DoW Applications](<../../../dice-vault/DICE/05 Key Limitations of SOTA MAS for DoW Applications/Key Limitations of SOTA MAS for DoW Applications.md>) · [§06 — Controlled Emergence is Key to Mission-Aligned Scalable AI Collective](<../../../dice-vault/DICE/06 Controlled Emergence is Key to Mission-Aligned Scalable AI Collective/Controlled Emergence is Key to Mission-Aligned Scalable AI Collective.md>) · [§07 — Decentralized Self-Organization and Local Control in AI Collectives](<../../../dice-vault/DICE/07 Decentralized Self-Organization and Local Control in AI Collectives/Decentralized Self-Organization and Local Control in AI Collectives.md>) · [§08 — TA1 - Self-Organization for Distributed Planning and Execution](<../../../dice-vault/DICE/08 TA1 - Self-Organization for Distributed Planning and Execution/TA1 - Self-Organization for Distributed Planning and Execution.md>) · [§12 — TA1-TA2 Interdependence - Coordination Needs and Enables Control](<../../../dice-vault/DICE/12 TA1-TA2 Interdependence - Coordination Needs and Enables Control/TA1-TA2 Interdependence - Coordination Needs and Enables Control.md>) · [§13 — TA3 - Testing and Evaluation - Digital Society of Agents](<../../../dice-vault/DICE/13 TA3 - Testing and Evaluation - Digital Society of Agents/TA3 - Testing and Evaluation - Digital Society of Agents.md>) · [§14 — Notional Program Metrics](<../../../dice-vault/DICE/14 Notional Program Metrics/Notional Program Metrics.md>) · [§15 — Program Schedule](<../../../dice-vault/DICE/15 Program Schedule/Program Schedule.md>) · [Q&A Clarifications](<../../../dice-vault/DICE/Q&A Clarifications.md>)
