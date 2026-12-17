---
title: "DICE Collective Tech Stack"
status: active
tags: [dice, stack, home]
---

# DICE Collective Tech Stack

A concept/type stack derived from the DICE Proposers' Day briefing, transcripts, engineering extractions, and Q&A clarifications. It is a **map of capability layers and small package types**, not a final architecture or vendor selection.

- **Primary DICE vault:** [DICE presentation reconstruction](../../dice-vault/DICE/Home.md)
- **Q&A clarifications:** [DICE Q&A Clarifications](<../../dice-vault/DICE/Q&A Clarifications.md>)
- **Coverage map:** [Coverage Matrix](<Coverage Matrix.md>) — requirements/concepts traced to layer(s)
- **Q&A disposition index:** [Q&A Disposition](<Q&A Disposition.md>) — all 114 questions reviewed and dispositioned
- **Missing-layer review:** [Missing Layers](<Missing Layers.md>)

## Stack overview illustration

![DICE Collective Tech Stack overview](assets/dice-stack-overview.svg)

*Overview: the seven primary stack layers (blue stack, left) and the three vertical/cross-cutting layers (`06`, `07`, `09`) plus baked-in DICE constraints (right). Layering only — no arrows by design (no sequencing implied); the right column spans the stack.*

![DICE stack cross-layer interactions](assets/dice-stack-interactions.svg)

*Interactions: navy arrows show directional flow (mission intent, control/coordination, execution, foundation); the cyan double-direction pair between `02` and `05` is the coordination expectations ↔ controller guarantee-contract exchange; dashed connectors indicate that `06`/`07`/`09` are associated with every layer above (shown at the foundation for layout).*

## Layers

### Primary stack layers (bottom-up)

| Layer | Directory | Responsibility | DICE anchor |
|---|---|---|---|
| **00 Compute & Scale Runtime** | [00-compute-scale-runtime](00-compute-scale-runtime/README.md) | Model inference/runtime substrate, compute budgeting, scalable simulation and communication capacity | §13–§15; Q42/Q56/Q77/Q89/Q96/Q106 |
| **01 P2P / Communication** | [01-p2p-communication](01-p2p-communication/README.md) | Sparse peer discovery/messaging, topology, degraded/comms-denied operation | §03, §07, §08, §14; Q53, Q72, Q73, Q97 |
| **02 Coordination / Agreement (TA1)** | [02-coordination-agreement](02-coordination-agreement/README.md) | Distributed mission decomposition/planning, allocation, consensus/context fusion, adaptation | §03, §05, §07–§09; Q31, Q37, Q38, Q98 |
| **03 State / Context / Memory** | [03-state-context-memory](03-state-context-memory/README.md) | Local memory/context, shared plan/context, evidence/provenance, consistency/invalidation | §03, §07, §10, §11; Q53, Q73, Q95 |
| **04 Agent Execution / Inference** | [04-agent-execution-inference](04-agent-execution-inference/README.md) | Heterogeneous LLM/VLM/VLA agents, local adaptor, tools/actions in simulation, vendor-agnostic access | §03, §04, §07, §10; Q24/Q25, Q47, Q65, Q69, Q75, Q79, Q95 |
| **05 Local Control / Alignment (TA2)** | [05-local-control-alignment](05-local-control-alignment/README.md) | Role coherence, mission alignment, uncertainty, interventions/fallback, coordination guarantee contract | §06, §07, §10–§12, §14; Q11, Q50, Q69, Q92–Q95 |
| **08 Mission / Application** | [08-mission-application](08-mission-application/README.md) | Human mission assignment, oversight/authority, DoW use cases, mission-level guarantee/assurance | §01–§03, §12, §15–§16; Q3, Q6, Q11, Q34, Q55, Q90 |

### Vertical / cross-cutting layers

| Layer | Directory | Responsibility | DICE anchor |
|---|---|---|---|
| **06 Resilience / Trust / Controlled Emergence** | [06-resilience-trust-controlled-emergence](06-resilience-trust-controlled-emergence/README.md) | Failure/compromise/rogue/conflict containment, resilience levels, emergence bounds, assurance | §03, §05–§08, §13–§14; Q6, Q11, Q13, Q15, Q28, Q53 |
| **07 Evaluation / Digital Society (TA3)** | [07-evaluation-digital-society](07-evaluation-digital-society/README.md) | Simulation domains, scenarios, experiments, perturbations, metrics, baselines, open evaluation | §13–§15; Q4, Q5, Q26, Q34, Q55, Q77, Q91, Q108, Q114 |
| **09 Observability / Audit / Interoperability** | [09-observability-audit-interoperability](09-observability-audit-interoperability/README.md) | Metrics/telemetry, audit/provenance, capability registry, interface conformance, reproducibility | §10, §13–§15; Q65, Q77, Q79 |

> **Placement note:** `00` is a foundation layer; `06`, `07`, and `09` are also shown as vertical/cross-cutting because they touch every technical layer. `08` is the mission/application layer at the top of the stack. Role evolution, reputation, and mechanism design are mapped inside `05`/`02` rather than given separate layers; see [Missing Layers](<Missing Layers.md>).

## Metric ownership rule

- The **layer owning the phenomenon defines the metric construct** (e.g., `02` scalability/adaptability/mission complexity; `05` role coherence/diversity; `06` resilience/compromise containment; `03` context inconsistency/incompleteness).
- **`07` Evaluation / Digital Society owns the measurement contract, experiment harness, baselines, thresholds, and evaluation conditions.**
- **`09` owns telemetry/collection schemas and reproducible evidence packaging** (without exposing ground truth to agents).

## Inter-layer boundaries

- **Simulation runtime:** `00` = compute scheduler/worker pool/scale envelope; `07` = simulation semantics, domain models, scenario engine, and TA3-owned environment (`Q5`).
- **Agent provisioning:** agents/models are supplied by the TA3 T&E performer (`Q79`); `04` owns the DICE-side adaptor, capability manifest, access probes, and simulation I/O — not agent construction.
- **Interaction/communication scaling:** `01` is primary owner of topology/message scaling; `00` supports capacity/scale runtime; `02` supports protocol logic.
- **Governance/authority:** human→collective authority is owned by `08`; organizational role/authority delegation provisionally mapped to `02`/`06`; trust lineage/revocation to `06`. See [Missing Layers](<Missing Layers.md>).

## How to use this stack

- For **experts in a field**, start with the layer whose responsibility matches your discipline; read its DICE mapping table to see the concrete requirements and source anchors, then inspect the linked DICE vault sections/Q&A for detail.
- For **problem discovery**, use a layer’s mapped requirements and open questions as the starting point, then run `dice-problem-discovery` / `dice-package-scoping` workflows.
- **Layer ownership** is intentionally many-to-many: a requirement has a primary layer and optional supporting layers, reflecting real cross-layer couplings (e.g., coordination↔control, context↔execution, evaluation↔everything).
- **Unresolved tensions** remain visible: fixed models vs adaptor memory (`Q95` vs `Q24/Q25`), hybrid local centralization (`Q37/Q38` boilerplate), BAA-deferred attack models/simulation fidelity, and notional metrics.

## Scope boundaries

- **No global ledger/global truth:** DICE assumes partial observability, sparse communication, and no shared truth — unlike a blockchain stack.
- **No trustless/token economics:** DICE is about controlled mission-aligned emergence under human-specified objectives, not adversarial-only consensus or token incentives. It does not require a global ledger/global truth; blockchain-inspired consensus remains an illustrative candidate approach (`§09`), not a base-layer requirement.
- **Simulation-only evaluation:** no physical platforms, real-world experiments, hardware budgets, or GFE compute (`Q8`, `Q17`, `Q32`, `Q42`).
- **Program/administrative constraints** (joint TA1+TA2 proposals, TA3 exclusion, BAA supersession, phases/down-select) are tracked in the [Coverage Matrix](<Coverage Matrix.md>) as non-stack constraints, not as fake technical layers.
