---
title: "00 — Compute & Scale Runtime"
layer_id: "00-compute-scale-runtime"
kind: foundation
status: active
tags: [dice, stack, layer, compute, scale]
---

# 00 — Compute & Scale Runtime

**Stack position:** foundation layer beneath all other layers. **Primary DICE anchor:** scalability metrics/phase targets and simulation/evaluation scale constraints.

## Purpose

Provide the execution and scaling substrate for heterogeneous agent inference and large-scale multi-agent simulation: model/runtime hosting, compute budgeting, efficient inference, simulation scheduling, and communication-capacity scaling.

## Scope and non-goals

- **In scope:** inference/runtime substrate for open-weight and closed models; compute profiling/budgeting; scalable simulation scheduler/worker pool; sparse-communication capacity; phase-scale targets.
- **Ownership boundary:** `00` owns execution/scheduling/compute capacity; `07` owns simulation semantics, domain models, scenario engine, and the TA3-owned environment (`Q5`).
- **Not in scope:** simulation semantics/domains (`07`); model/agent semantics and adaptor contracts (`04`), coordination protocol logic (`02`), evaluation metrics/experiments (`07`), security/resilience policy (`06`).

## DICE mapping

| DICE requirement / concept | Source evidence | Role in this layer |
|---|---|---|
| Scale targets: 500 → 5K → 100K agents; 5K → 50K → 1M interaction steps | §14 slide 16; transcript `34:39–37:29` | Primary supporting target (evaluated in `07`) |
| Communication/interaction scaling: O(N²) → O(N log N) → O(N), moving from all-pairs toward sparse/decentralized communication | §14 transcript `36:26–37:29`; §15 schedule | Supporting scaling constraint on runtime; primary topology/protocol ownership in `01`, protocol logic in `02` |
| Phase progression: Decentralization (9m) → Robustness (15m) → Scale (12m); simulation releases and transition-ready use cases | §15 slide 17; §14 | Supporting capability maturation |
| Simulation-only program scope; coarse-grained simulation acceptable; no physical platforms/hardware | §13 slide 15; transcript `31:54–33:06`; Q8, Q17, Q32 | Primary execution constraint (simulation runtime) |
| Common simulation environment managed by TA3 performer(s); open-source tools encouraged | Q5, Q91 | Supporting runtime hosting for `07` |
| No GFE for compute: teams describe existing compute/access and budget additional cost | Q42, Q56, Q89, Q96, Q106 | Primary resource constraint |
| Heavy use of **non-latest closed models** expected to support heterogeneity; efficient agentic inference/small reasoning models encouraged for open-weight | Q42, Q56, Q89, Q96, Q106 | Primary workload assumption for `04`/`00` |
| No constraint on LLM parameter count | Q43 | Supporting workload assumption |
| Benchmark/evaluation scale numbers correspond to formal evaluation settings | Q77 | Primary scale target shared with `07` |
| Existing simulation environments support ~2,000–5,000 agents; DICE targets 100K agents by year 3 | §13 transcript `31:54–33:06`; transcript `32:26–33:06` | Supporting SOTA-baseline/scale gap (evaluation in `07`) |

## Interfaces and dependencies

- **Supplies:** model inference/runtime substrate to `04`; simulation compute/scheduling to `07`; message transport capacity/scaling to `01`.
- **Receives:** workload/scale requirements and evaluation gates from `07`/`08`; model-access constraints from `04`/`05`.
- **Cross-layer:** must expose telemetry/resources to `09`; support failure/adversarial workload injection from `06`/`07`.

## Candidate package/feature types

- Heterogeneous model inference runtime/adapter service
- Compute budget/profiling and resource accounting package
- Scalable simulation scheduler / worker pool
- Sparse message transport/scaling testbed
- Experiment scale benchmark / load generator
- Runtime resource telemetry and capacity diagnostics

## Open questions / validation

- What compute envelope and budget assumptions are actually available to performers without GFE?
- How should interaction-complexity targets be measured and enforced at 100K agents/1M interactions?
- How do non-latest closed models and heterogeneous vendors affect reproducible benchmarking?
- What simulation runtime determinism/reproducibility guarantees are needed at scale?
- What are the concrete phase gates for simulation releases and scale targets (BAA-authoritative)?

## Related DICE sections

- §13 TA3 simulation/evaluation constraints; §14 Notional Program Metrics; §15 Program Schedule; Q&A: Q5, Q8, Q17, Q32, Q42, Q43, Q56, Q77, Q89, Q91, Q96, Q106.

**DICE source links:** [§13 — TA3 - Testing and Evaluation - Digital Society of Agents](<../../../dice-vault/DICE/13 TA3 - Testing and Evaluation - Digital Society of Agents/TA3 - Testing and Evaluation - Digital Society of Agents.md>) · [§14 — Notional Program Metrics](<../../../dice-vault/DICE/14 Notional Program Metrics/Notional Program Metrics.md>) · [§15 — Program Schedule](<../../../dice-vault/DICE/15 Program Schedule/Program Schedule.md>) · [Q&A Clarifications](<../../../dice-vault/DICE/Q&A Clarifications.md>)
