---
title: "08 — Mission / Application"
layer_id: "08-mission-application"
kind: primary
status: active
tags: [dice, stack, layer, mission, application, governance]
---

# 08 — Mission / Application Layer

**Stack position:** top layer where human mission intent, DoW use cases, oversight, and governance meet the collective. **Primary DICE anchor:** human high-level mission assignment, operational context, DoW relevance, control/under-control contract.

## Purpose

Translate human mission objectives and DoW use-case constraints into the collective's operating context; provide command/oversight interfaces, authority/intervention boundaries, mission-level guarantee/assurance expectations, and application workflows without prescribing a monolithic application.

## Scope and non-goals

- **In scope:** mission objective/intent representation; human command/oversight; authority/intervention expectations; DoW use-case alignment; hybrid workflow+decentralized orchestration context; guarantee/assurance at mission level; after-action/audit views.
- **Not in scope:** agent/coordination/control implementation (`02`–`05`); simulation/metrics harness (`07`); program award rules (tracked separately as non-stack constraints).
- **Scope boundary:** system executes autonomously after mission assignment; human role primarily high-level mission assignment (`Q3`, `Q90`).

## DICE mapping

| DICE requirement / concept | Source evidence | Role in this layer |
|---|---|---|
| Operational contexts: DoW missions and disaster-response settings; unpredictable high-tempo, dynamic environments | §01 slide 3; transcript `00:12–00:36` | Primary mission envelope |
| Human specifies mission objective; AI collective determines real-time adaptive collaboration; remain under control | §02 slide 4; transcript `01:00–01:39` | Primary human–collective control contract |
| Human interaction primarily high-level mission assignments; autonomous execution without continuous human intervention after initial mission | Q3, Q90 | Primary |
| Move beyond human-directed orchestration/centralized planning; target self-organizing AI teams for workflow-free dynamic missions | §01, §04, §16 closing scope | Primary mission/application context |
| Use cases must be DoW-relevant; final systems expected hybrid of workflow orchestration + DICE decentralized approaches | Q34, Q55; §15 transcript `37:43–38:23` | Primary scope/application constraint |
| Guarantee/assurance expectations; controlled emergence under mission control; alignment with assurance frameworks anticipated | §12; §02; Q6, Q11 | Primary mission-level assurance context (with `05`/`06`) |
| Mission-level objective/guarantee contract exchange with controller/coordinator | §12 slide 14; transcript `31:06–31:46` | Primary governance/contract interface (with `02`/`05`) |
| Mission complexity/use-case criteria for when decentralization benefits | §15 transcript `37:43–38:23`; §05 | Primary use-case selection criteria |
| Human actors in decentralized/HITL settings: TA3 simulation could include simulated human agents; broader human-actor coordination not resolved | Q36 | Supporting scope/open question |
| Intra-collective authority/trust lineage (organizational roles/subordinates; Q27/Q93 BAA-deferred) | Q27, Q93, Q14 | Open governance/authority question; human→collective authority owned here, inter-agent authority provisionally `02`/`06` |

## Interfaces and dependencies

- **Downstream:** mission objective/constraints to coordination (`02`) and local control (`05`); DoW use cases/scenarios to evaluation (`07`); authority/assurance constraints to resilience (`06`).
- **Upstream feedback:** evaluation results, audit/observability (`09`), assurance/knowledge from control (`05`).
- **Cross-layer:** human mission assignment vs autonomous execution boundary; guarantee contracts; policy/assurance hooks.

## Candidate package/feature types

- Mission objective/intent schema and validation
- Commander/operator command and oversight interface
- Authority/intervention policy hooks
- Guarantee/assumption contract management
- Use-case mission application adapters (e.g., logistics, disaster response, contested ops)
- Assurance/after-action review evidence view

## Open questions / validation

- What remains human-directed vs delegated under "beyond human-directed orchestration"?
- What is the operational definition of "under control" and authority boundaries?
- How is a mission objective represented/communicated, and how are real-time collaboration decisions bounded?
- What qualifies as a workflow-free, dynamic DoW-relevant use case?
- How is the hybrid workflow + decentralized approach balanced and evaluated?
- What is required for transition-ready use-case demonstration?

## Related DICE sections

- §01, §02, §03, §04, §05, §12, §15, §16; Q&A: Q3, Q6, Q11, Q34, Q55, Q74, Q90.

**DICE source links:** [§01 — Challenges of Planning in Unpredictable High-tempo Environments](<../../../dice-vault/DICE/01 Challenges of Planning in Unpredictable High-tempo Environments/Challenges of Planning in Unpredictable High-tempo Environments.md>) · [§02 — Decentralized Artificial Intelligence through Controlled Emergence](<../../../dice-vault/DICE/02 Decentralized Artificial Intelligence through Controlled Emergence/Decentralized Artificial Intelligence through Controlled Emergence.md>) · [§03 — Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives](<../../../dice-vault/DICE/03 Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives/Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives.md>) · [§04 — State of the Art - Orchestration of Agents with Diverse Roles and Expertise](<../../../dice-vault/DICE/04 State of the Art - Orchestration of Agents with Diverse Roles and Expertise/State of the Art - Orchestration of Agents with Diverse Roles and Expertise.md>) · [§05 — Key Limitations of SOTA MAS for DoW Applications](<../../../dice-vault/DICE/05 Key Limitations of SOTA MAS for DoW Applications/Key Limitations of SOTA MAS for DoW Applications.md>) · [§12 — TA1-TA2 Interdependence - Coordination Needs and Enables Control](<../../../dice-vault/DICE/12 TA1-TA2 Interdependence - Coordination Needs and Enables Control/TA1-TA2 Interdependence - Coordination Needs and Enables Control.md>) · [§15 — Program Schedule](<../../../dice-vault/DICE/15 Program Schedule/Program Schedule.md>) · [§16 — DICE Program](<../../../dice-vault/DICE/16 DICE Program/DICE Program.md>) · [Q&A Clarifications](<../../../dice-vault/DICE/Q&A Clarifications.md>)
