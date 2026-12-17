---
title: "04 — Agent Execution / Inference"
layer_id: "04-agent-execution-inference"
kind: primary
status: active
tags: [dice, stack, layer, agents, inference, adaptor]
---

# 04 — Agent Execution / Inference Layer

**Stack position:** execution layer for heterogeneous agents/models and the local adaptor. **Primary DICE anchor:** heterogeneous, multi-vendor, plug-and-play agents; local adaptor; simulation actions/tools.

## Purpose

Host and abstract heterogeneous agent/model instances (LLMs, VLMs, VLAs; open-weight and closed APIs), provide capability/role descriptions, local adaptor interfaces, tool/action execution within simulation, and vendor-agnostic interoperability.

## Scope and non-goals

- **In scope:** agent/model adapters; capability/role manifests; local adaptor runtime; open/closed access probes; tool/action interfaces into simulation; proxy-model bridge; conformance tests.
- **Not in scope:** model training/fine-tuning policy (open tension); local control algorithms (`05`), coordination policy (`02`), simulation/evaluation logic (`07`).
- **Provisioning boundary (Q79):** agent instances are supplied by the TA3 T&E performer, not built by TA1/TA2; this layer's DICE-side deliverable is the **adaptor, capability manifest, access probes, and simulation I/O** — not agent construction.
- **Runtime constraint:** underlying agent models are fixed; agents can learn via memory controlled by adaptor (`Q95`). Fine-tuning questions `Q24/Q25` remain unresolved by generic Q&A answers.

## DICE mapping

| DICE requirement / concept | Source evidence | Role in this layer |
|---|---|---|
| Foundation models include LLMs, VLMs, VLAs; agents wrap FMs with roles, memory, tools | §04 slide 6; Q47, Q75, Q107 | Primary |
| Diverse roles/expertise across agents; heterogeneous models/modalities; plug-and-play, multi-vendor SOTA integration | §03 slide 5; §04 slide 6; §10 | Primary |
| TA1 coordination and TA2 control must support heterogeneous agents provided by TA3 | Q24, Q25; Q79 | Primary interface constraint |
| Local adaptor per agent: interfaces with one agent, controls agent, mediates conversations | §03 slide 5; §07 slide 9; transcript `16:33–18:28` | Primary adaptor boundary |
| Local adaptor should be vendor-agnostic; multi-vendor interoperability is an evaluation strength | Q65 | Primary requirement |
| Closed-model TA2 control access limited to standard agentic frameworks, not deep internal states | Q69 | Primary access constraint |
| Underlying models fixed; learning via adaptor-controlled memory | Q95 | Primary constraint (with `03`/`05`) |
| No constraint on model parameter count | Q43 | Scope note |
| Planning and execution in simulated world; sensors/actuators abstract defined by simulation; input modalities defined by TA3 | Q108, Q114, Q85; §13 | Primary simulation action interface |
| Attention quadratic context cost / autoregressive hallucination under ambiguous or contradictory info | §05 slide 7 | Supporting limitation/bottleneck |
| Commercial advances continue; adapt approach to heterogeneous architectures/vendors | §03 transcript `05:23–06:13`; §04 | Primary portability requirement |
| Phase-1 portability assumptions across vendors described by proposals; program aims at heterogeneous agents | Q67 | Supporting evaluation/portability assumption |
| Mixed foundational-model and analytic-reasoning agents coordinating (e.g., via auctions) allowed | Q113; Q7 (hybrid ML/symbolic); Q111 (BAA-deferred) | Primary technical scope |
| Vendor/purpose-rights handling for closed-model internals/source | Q66 (BAA pointer) | Supporting access/rights assumption |
| Homogeneous-agent assumptions allowed if described? Q82 generic describe-assumptions | Q82 | Open assumption |

## Interfaces and dependencies

- **Below:** inference/compute runtime (`00`); communication (`01`) for mediated conversations.
- **Lateral:** provides local decision/action execution to coordination (`02`); reads/writes context/memory (`03`); exposes agent/model surface to local control (`05`).
- **Above/cross:** capabilities/roles for mission/use cases (`08`); registry/conformance (`09`); evaluation scenarios (`07`); failure signals to `06`.

## Candidate package/feature types

- Open-weight agent/model adapter (including access probes for activations/weights where available)
- Closed-model/standard-agentic-API adapter
- Agent capability/role manifest and registry entry
- Local adaptor runtime and control/tool interface
- Simulation tool/action/sensor/actuator adapter
- Proxy-model bridge for closed models
- Vendor-agnostic adapter conformance suite

## Open questions / validation

- What is the scope and formal contract of the local adaptor?
- How do open-weight and closed-model access differ for control/tools/memory?
- What capability/role description is needed for heterogeneous composition?
- How to validate multi-vendor portability and plug-and-play?
- How to expose simulation tools/actions and abstract sensors/actuators?
- How to reconcile fixed models (`Q95`) with fine-tuning/adaptation questions (`Q24/Q25`)?

## Related DICE sections

- §03, §04, §05, §07, §10, §11; Q&A: Q24, Q25, Q43, Q47, Q65, Q69, Q75, Q79, Q85, Q95, Q107, Q108, Q114.

**DICE source links:** [§03 — Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives](<../../../dice-vault/DICE/03 Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives/Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives.md>) · [§04 — State of the Art - Orchestration of Agents with Diverse Roles and Expertise](<../../../dice-vault/DICE/04 State of the Art - Orchestration of Agents with Diverse Roles and Expertise/State of the Art - Orchestration of Agents with Diverse Roles and Expertise.md>) · [§05 — Key Limitations of SOTA MAS for DoW Applications](<../../../dice-vault/DICE/05 Key Limitations of SOTA MAS for DoW Applications/Key Limitations of SOTA MAS for DoW Applications.md>) · [§07 — Decentralized Self-Organization and Local Control in AI Collectives](<../../../dice-vault/DICE/07 Decentralized Self-Organization and Local Control in AI Collectives/Decentralized Self-Organization and Local Control in AI Collectives.md>) · [§10 — TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience](<../../../dice-vault/DICE/10 TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience/TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience.md>) · [§11 — TA2 Basis of Confidence - Activation Steering Reinforcing Role Improves Performance](<../../../dice-vault/DICE/11 TA2 Basis of Confidence - Activation Steering Reinforcing Role Improves Performance/TA2 Basis of Confidence - Activation Steering Reinforcing Role Improves Performance.md>) · [§13 — TA3 - Testing and Evaluation - Digital Society of Agents](<../../../dice-vault/DICE/13 TA3 - Testing and Evaluation - Digital Society of Agents/TA3 - Testing and Evaluation - Digital Society of Agents.md>) · [Q&A Clarifications](<../../../dice-vault/DICE/Q&A Clarifications.md>)
