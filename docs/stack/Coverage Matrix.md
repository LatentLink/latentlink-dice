---
title: "DICE → Stack Coverage Matrix"
status: active
tags: [dice, stack, coverage, traceability]
---

# DICE → Stack Coverage Matrix

This matrix maps DICE requirements, properties, constraints, metrics, and Q&A clarifications reviewed from the vault to a **primary layer** and optional **supporting layer(s)**. See [Q&A Disposition](<Q&A Disposition.md>) for the 114-question review and [Missing Layers](<Missing Layers.md>) for borderline/coverage conclusions. Layer numbers:

`00` Compute & Scale Runtime · `01` P2P / Communication · `02` Coordination / Agreement (TA1) · `03` State / Context / Memory · `04` Agent Execution / Inference · `05` Local Control / Alignment (TA2) · `06` Resilience / Trust / Controlled Emergence · `07` Evaluation / Digital Society (TA3) · `08` Mission / Application · `09` Observability / Audit / Interoperability

See [Missing Layers](<Missing Layers.md>) for the coverage conclusion and borderline concepts.

## Section 01 — Challenges of Planning

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| DoW + disaster-response mission settings; unpredictable, high-tempo, dynamic environments | 08 | 07, 02 | §01 slide 3; transcript `00:12–00:36` |
| Move beyond human-directed orchestration/centralized planning; current approach slow/rigid/fragile | 02 | 05, 08 | §01 slide 3; transcript `00:29–00:36` |
| Reference scenarios (earthquake relief, wildfire, contested battlefield) | 07 | 08 | §01 slide 3 images |

## Section 02 — Program Objective

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Theory and algorithms for decentralized coordination | 02 | 05, 07 | §02 slide 4 |
| Theory and algorithms for local inference control | 05 | 04, 07 | §02 slide 4 |
| Scalable, adaptive, resilient collective of heterogeneous agents executing sustained long-horizon missions in contested environments | 02, 05, 06 | 07, 08, 04 | §02 slide 4; transcript `01:15–01:39` |
| Human specifies mission objective; AI collective determines real-time adaptive collaboration; remain under control | 08 | 05, 02, 06 | §02 slide 4; transcript `01:00–01:39`; Q3, Q90 |
| Controlled emergence (not unmanaged emergence) | 06 | 05, 07 | §02; Q11 |

## Section 03 — Future Conflicts / Required Properties

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Four properties: Scalable / Adaptable / Resilient / Plug-and-play | 02, 05, 06, 04 | 07 | §03 slide 5 |
| Partial observability, partially synchronized world models, bandwidth limits prevent single shared world model, no shared truth | 03 | 01, 02 | §03 slide 5; transcript `03:54–04:28`; Q73 |
| Local decisions from local observation/world model (E/A/O) | 02 | 03, 04 | §03 slide 5 |
| Shared plan/context exchanged with other agents | 03 | 02, 01 | §03 slide 5 |
| Failure/adversary conditions: Failure, Compromised, Rogue, Conflicting Information (benign/malicious), Broken Link, drop-offs, adversarial attacks | 06 | 01, 02, 03 | §03 slide 5; transcript `04:43–05:16` |
| Local adaptor per agent: interfaces locally with one agent, controls it, mediates inter-agent conversation | 04 | 05, 02 | §03 slide 5; §07 slide 9 |
| Plug-and-play heterogeneous multi-vendor SOTA integration / transfer across architectures & vendors | 04 | 09, 00 | §03 slide 5; transcript `05:23–06:13`; Q47, Q65, Q79 |

## Section 04 — State of the Art

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Diverse roles/expertise; heterogeneous model modalities LLM/VLM/VLA; FM→SAS→centrally orchestrated MAS baseline | 04 | 02, 08 | §04 slide 6; Q47, Q75, Q107 |
| Workflow-free dynamic missions; centralized orchestration breaks when workflows unavailable; decentralized self-organization target | 02 | 08, 05, 07 | §04 slide 6; transcript `08:09–08:34` |
| Evaluate against centralized orchestration, aggregation/voting, debate/forum baselines | 07 | 02 | §04 slide 6; transcript `07:38–08:09` |

## Section 05 — Key Limitations of SOTA MAS

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Limited scalability: performance deteriorates with agent count/task complexity; ~50–100 agent current limit | 02 | 00, 07 | §05 slide 7; transcript `10:04–10:44` |
| Poor adaptability: structured/workflow gain (+81%) vs unstructured/evolving degradation (−50%) due to coordination overhead | 02 | 05, 07 | §05 slide 7; transcript `11:01–11:47` |
| Compromise of one agent cascades/infects entire MAS; larger MAS spreads faster | 06 | 02, 05, 07 | §05 slide 7; transcript `11:47–12:05` |
| Fundamental bottleneck: attention quadratic context cost | 04 | 03, 00 | §05 slide 7 |
| Fundamental bottleneck: centralized coordination complexity / centralized control impedes adaptation | 02, 05 | 01, 00 | §05 slide 7 |
| Fundamental bottleneck: autoregressive hallucination under ambiguous/contradictory info | 04 | 03, 05, 06 | §05 slide 7 |
| Mission complexity metric beyond agent/interaction counts (task graph, density, diameter) | 07 | 02, 09 | §05 slide 7; transcript `08:59–10:24` |

## Section 06 — Controlled Emergence

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Isolated self-evolving collective → alignment drift, coherence loss, forked reasoning, emergent misbehavior, entropy increase | 06 | 05, 07 | §06 slide 8; transcript `13:11–16:05` |
| External control / dampen incoherence / constrain emergence / prevent misbehavior & leakage | 06 | 05, 03, 08 | §06 slide 8; transcript `15:16–16:05` |
| Observable alignment/coherence metrics; evaluate collective amplification of injected/ambiguous info | 07 | 05, 06 | §06 slide 8; transcript `14:21–15:16` |

## Section 07 — Decentralized Self-Organization & Local Control

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Local adaptor contains two components: peer-to-peer coordination + local inference control | 04 | 02, 05 | §07 slide 9; transcript `16:33–18:28` |
| Peer coordination responsibility: distributed task planning | 02 | 03, 04 | §07 slide 9; transcript `17:04–17:27` |
| Peer coordination responsibility: robust information fusion under conflicting/malicious info/partial obs | 02 | 03, 06 | §07 slide 9; transcript `17:27–17:55` |
| Local inference control: constrain emergent behavior; individual coherence + collective mission alignment | 05 | 06, 08 | §07 slide 9; transcript `17:57–18:28` |
| Internet-like scalable behavior via simple local rules | 02 | 01 | §07 transcript `16:33–16:57` |
| TA3 evaluation design: elicit behaviors; judge good/bad behaviors | 07 | 05, 06 | §07 transcript `18:45–19:10` |

## Section 08 — TA1

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Peer-to-peer coordination protocol for distributed mission decomposition into agent tasks; local decisions; partial views | 02 | 01, 03, 04 | §08 slide 10 |
| Only peer-to-peer interaction; no centralized planner assumed | 02 | 01 | §08 slide 10 |
| Adapt to failures/compromises; prevent propagation of corrupted information | 06 | 02, 05 | §08 slide 10 |
| TA1 metrics: # agents, # interactions, # failures/compromises, MSR, time to recover original MSR | 07 | 09, 02 | §08 slide 10; §14 |
| Candidate approaches (distributed auction, MARL, Byzantine consensus, game-theoretic mechanism design) — illustrative, not mandated | 02 | 05, 09 | §08 slide 10; transcript `20:21–21:50` |
| External and within-network perturbations; recovery to original performance; mission complexity metric open need | 07 | 06, 02 | §08 slide 10; transcript `21:50–22:30` |

## Section 09 — TA1 Basis of Confidence

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Decentralized decomposition (AgentNet) can outperform scripted workflow-based MAS on some tasks | 02 | 07 | §09 slide 11; transcript `22:30–23:04` |
| Consensus methods more robust than vote/debate under false/malicious information | 02 | 06, 03 | §09 slide 11; transcript `23:04–23:22` |
| Mechanism design/incentives sustain cooperative equilibrium in shared-resource tasks | 02 | 05 | §09 slide 11; transcript `23:22–24:33` |
| Evidence limits: limited scalability over simple missions; need benchmark + mission-level tests | 07 | 02 | §09 slide 11; transcript `24:33` |

## Section 10 — TA2

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Local controller for a single agent over long time horizon | 05 | 04 | §10 slide 12 |
| Preserve role coherence + mission alignment under uncertainty/adversarial perturbations | 05 | 04, 06, 07 | §10 slide 12; transcript `24:44–27:38` |
| Support open-weight and closed models; model-agnostic local control contract | 05 | 04, 09 | §10; Q69, Q95 |
| Balance constraining behavior vs cognitive agility/diverse novel actions; avoid deterministic/single-choice collapse | 05 | 07 | §10 slide 12; transcript `26:08–27:22` |
| TA2 metrics: role coherence length, attack strength, context inconsistency/incompleteness | 07 | 05, 06, 03 | §10 slide 12; §14 |
| Candidate levers: activation steering, hierarchical memory/context engineering, uncertainty quantification/semantic entropy | 05 | 04, 03 | §10 slide 12; transcript `25:24–26:08` |
| Multi-turn/inter-agent interaction evaluation; adversarial perturbation | 07 | 05 | §10 transcript `27:22–27:38` |

## Section 11 — TA2 Basis of Confidence

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Platonic representation hypothesis / cross-model representation similarity; proxy control for closed models | 05 | 04, 09 | §11 slide 13; transcript `27:46–28:57` |
| Role vectors / activation steering: negation, reinforcement/magnification, subspace identification | 05 | 04 | §11 slide 13; transcript `28:57–29:28` |
| Limitations: single-request prompts not continuous multi-turn control; transfer/stability validation open | 05 | 07, 04 | §11 slide 13 |
| Cross-model control strategy and validation of genuine coherence vs benchmark artifact | 05 | 04, 07 | §11 implications |

## Section 12 — TA1–TA2 Interdependence

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Coordination needs controllable agents with role coherence across interaction steps; control enforces coordination constraints while preserving novel action discovery | 05 | 02 | §12 slide 14; transcript `30:18–31:06` |
| Coordination sets expectations/invariance properties; controller returns guarantee contract; coordination designed around it | 02, 05 | 08, 04 | §12 slide 14 diagram; transcript `31:06–31:46` |
| Peer agents may form monitoring/control network; trust assumptions open | 06 | 02, 05 | §12 transcript `30:18–31:06` |
| Integrated coordination-control solutions required; TA1+TA2 joint effort | 02, 05 | — | §12 slide 14; §16; Q30, Q61, Q64 |
| Evaluate coherence/constraint satisfaction and novelty/agility | 07 | 05 | §12 slide 14 |

## Section 13 — TA3 / Digital Society

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Scalable, open-ended simulation; long-horizon many agents; coarse-grained acceptable; physical/social/cyber domains | 07 | 00 | §13 slide 15; transcript `31:54–36:20` |
| Scenario design: distributed info gathering, ambiguous/contradictory evidence integration (not shared-prior amplification); elicit collaboration/competition/collusion | 07 | 03, 06, 02 | §13 slide 15 |
| Experiment 1 Scalability (many agents/interactions; MSR; peer coordination vs centralized) | 07 | 02 | §13 slide 15 |
| Experiment 2 Adaptability (failures/compromises/rogue; time to recover MSR; peer consensus vs centralized) | 07 | 06, 02, 05 | §13 slide 15 |
| Experiment 3 Resilience (direct attack, misleading/conflicting info; role coherence length; controller vs base) | 07 | 06, 05 | §13 slide 15 |
| Perturbation/failure/attack injection + metrics + baselines + open eval + scale/reproducibility | 07 | 06, 09, 00 | §13; §15; Q4, Q5, Q26, Q77, Q91 |
| Simulation-only/planning+execution/abstract sensors/DoW use cases/human agents possible | 07 | 08, 04 | Q8, Q17, Q34, Q36, Q55, Q108, Q114 |

## Section 14 — Notional Program Metrics

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| (notional) Scale targets: agents 500→5K→100K; interaction steps 5K→50K→1M | 07 | 00, 01, 02 | §14 slide 16 |
| (notional) Failures/compromises: 20% benign→20% Byzantine→33% | 06 | 07 | §14 slide 16 |
| (notional) Recovery to original MSR: O(N²)→O(N log N)→O(N) | 07 | 02, 06 | §14 slide 16 |
| (notional) Role coherence: 1K→1K adversarial→10K adversarial inference steps | 07 | 05 | §14 slide 16 |
| (notional) Domains: Physical+Social→Physical+Social+Cyber→Physical+Social+Cyber | 07 | 08 | §14 slide 16 |
| (notional, in-scope extra) complexity of emergent teaming structures; novelty of adaptation strategies; use-case-specific metrics | 07 | 02, 05 | §14 slide 16 |
| (phase scaling themes) Communication/interaction scaling O(N²)→O(N log N)→O(N); benign Phase 1, adversarial later, longer horizons Phase 3 | 01 | 00, 02, 07 | §14 transcript `36:26–37:29` |

## Section 15 — Program Schedule

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Phased capability maturation across TA1/TA2/TA3: decentralization→robustness→scale | 07 | 00, 02, 05, 06 | §15 slide 17 |
| Simulation releases and evaluation gates; centralized baseline Phase 1, team-vs-team Phase 2, Phase 2 down-select | 07 | 02, 05 | §15 slide 17; transcript `38:30–39:26` |
| Open evaluation framework publicly released; leaderboard/reproducibility | 07 | 09 | §15 slide 17; transcript `39:26–40:05` |
| Final systems expected hybrid of workflow orchestration and decentralized approach; identify use-case criteria | 02 | 08, 05 | §15 transcript `37:43–38:23` |
| Transition-readiness use cases; simulation releases/versioning | 07 | 08, 09 | §15 slide 17 |

## Section 16 — DICE Program

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Three TAs: TA1 P2P coordination for self-organization, TA2 local inference control, TA3 test/evaluation | 02, 05, 07 | 04 | §16 slide 18 |
| Closing scope: workflow-free dynamic settings; cognitive agility for effective intelligent AI teams | 08 | 02, 05, 07 | §16 slide 18; transcript `41:14–42:02` |
| Integrated TA1+TA2 effort; three phases with Phase 2 down-select | 02, 05 | 07 | §16 slide 18; §15; Q30, Q61 |

## Additional slide/transcript concept atoms (audit sweep)

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Emergent competition **and collaboration** among agents as TA1 design property; balance competition with mission alignment | 02 | 05, 07 | §07 slide 9; §02 transcript `00:41–00:56`; §02 extraction open question |
| Post-adaptation performance (not only time to recover) is an Experiment 2 output | 07 | 05, 02 | §13 transcript `33:06–34:31` |
| Sparse interaction as pathology (84.6% single-agent submolts; depth ≥2 0.5%) — acceptable sparsity vs symptomatic isolation | 01 | 07, 03 | §06 slide 8; transcript `13:11–14:21` |
| Distinguish autonomous drift from human-influenced/prompted behavior (15.3% vs 54.8% temporal fingerprinting) | 07 | 09, 06 | §06 slide 8; §06 extraction |
| Evaluation must include both structured/workflow and unstructured/evolving tasks | 07 | 02 | §05 extraction; transcript `10:54–11:47` |
| Periodic release of entropy as alternative to external controllers | 06 | 05 | §06 transcript `15:46–16:05` |
| Blackbox newcomer agents adapt to mechanism-design norms; how to prevent gaming/exploiting mechanism design open | 02 | 05, 06 | §09 slide 11; transcript `23:22–24:33` |
| Coherence degrades / performance variance rises rapidly under inter-agent interaction | 05 | 07 | §10 transcript `26:08–27:22` |
| Spanning-tree discovery expected route to O(N log N) interaction | 01 | 02 | §14 transcript `36:26–37:29` |
| Existing simulation environments support ~2,000–5,000 agents vs 100K target | 00 | 07 | §13 transcript `31:54–33:06` |
| Per-TA phase capability content (mechanism design→scale mechanism+robust consensus; scale planning/adaptation/accelerate recovery; role discovery/refinement; peer consensus reputation; cyberphysical simulation) | 02, 05, 07 | 00 | §15 slide 17 |
| Jointly Develop Local Adaptor as co-design obligation (slide 14 loop node) | 02, 05 | 04, 08 | §12 slide 14 diagram; transcript `31:06–31:46` |
| Intra-collective governance / authority boundaries / trust lineage / emergent hierarchy | 02, 06 | 08 | Q14, Q27, Q29, Q93 (BAA-deferred/boilerplate); §12 transcript `30:18–31:06`; §15 schedule |

## Q&A-derived requirements / constraints

| DICE requirement / concept | Primary | Supporting | Source |
|---|---|---|---|
| Human role: high-level mission assignment; autonomous collective after initial mission; no continuous intervention | 08 | 05, 02 | Q3, Q90 |
| Controlled emergence: stochastic/statistical guarantees; alignment/role coherence within bounds; not forced single outcome | 06 | 05, 07 | Q11 |
| Controlled emergence evaluated by structured metric-driven TA3 process/measurable outcomes | 07 | 06, 05 | Q4 |
| Common simulation environment managed by TA3 performer(s); open-source tools encouraged | 07 | 00, 09 | Q5, Q91 |
| Adversarial focus on local models and information received, not network infrastructure | 06 | 04, 05, 01 | Q53 |
| Resilience at policy, substrate, instrumentation levels | 06 | 02, 05, 03 | Q13 |
| Sparse communication (not all-to-all) / partial observability / comms-degraded/denied | 01, 03 | 02, 06 | Q72, Q73, Q97 |
| Coordinated subtasking / self-selected subteams in scope | 02 | 05 | Q98 |
| Heterogeneous TA3-provided agents; LLM/VLM/VLA mix; adaptor vendor-agnostic; no parameter limit | 04 | 00, 09 | Q24, Q25, Q43, Q47, Q65, Q75, Q79, Q107 |
| Closed-model access limited to standard agentic frameworks, not deep internal states | 04 | 05, 09 | Q69 |
| Fixed underlying models; agents learn via adaptor-controlled memory | 04 | 03, 05 | Q95 |
| Complementary representations; self-assessment of other agents' representations/uncertainties; learning about other agents/imitation | 05 | 04, 03 | Q92, Q93 follow-up, Q94 |
| Non-orchestrating capability-state fusion/discovery without central task assignment | 02 | 03 | Q31 |
| Hybrid local-centralization and central-auctioneer mechanism design | 02 | — | Q37, Q38 — boilerplate only / open tension |
| Phase 1 benign decentralization; Phase 2 adversarial robustness focus | 07 | 06 | Q26 |
| Formal evaluation scale numbers correspond to phase agent counts | 07 | 00 | Q77 |
| Time horizon in inference steps, not clock time | 05 | 07 | Q50 |
| Planning + execution in simulated world; abstract sensors/actuators; TA3 defines modalities; simulated human agents possible | 07 | 04, 08 | Q108, Q114, Q85, Q36 |
| Physical platforms/real-world experiments/hardware out of scope; no GFE for compute | 00 | 07, 08 | Q8, Q17, Q32, Q42, Q56, Q89, Q96, Q106 |
| Heavy use of non-latest closed models for heterogeneity; efficient inference/small reasoning models for open-weight | 00 | 04 | Q42, Q56, Q89, Q96, Q106 |
| Assurance alignment with existing frameworks anticipated | 06 | 08 | Q6 |
| Adaptive governance may be target of optimization/drift/adversarial manipulation (proposals state attack assumptions) | 06 | 07, 02 | Q28 |
| Non-ML local-rule substrates and diverse scientific approaches allowed | 02 | 01, 05 | Q10 |
| Agent architecture and inter-agent communication constraints are not directly coupled; use-case determined | 04 | 01, 02 | Q76 |
| Portability across vendors in Phase 1: proposals describe assumptions; program aims at heterogeneous agents | 04 | 07, 09 | Q67 |
| Supported inter-agent communication/input modalities described (e.g., text/vision); TA3 defines input modalities | 01 | 04, 07 | Q39, Q85 |
| Message size, encoded-data robustness, channel occupancy matter | 01 | 06 | Q87 |
| Hybrid statistical ML + symbolic/formal reasoning and mixtures of pretrained + analytic agents allowed | 04 | 02, 05 | Q7 (second half), Q113 |
| Remote attestation in scope? (boilerplate-only answer) | 06 | 09 | Q49 |
| Vendor purpose rights / closed-model internals and source access | 04 | 09 | Q66 (BAA pointer) |
| BAA provides list of citations highly relevant to TA3 concepts | 07 | — | Q103 |
| Governance/authority/trust lineage/emergent hierarchy questions (BAA-deferred/boilerplate/background) | 02, 06 | 08 | Q14, Q27, Q29, Q93 |

## Non-stack program / administrative constraints (tracked, not a layer)

These are important DICE constraints but not technical stack capabilities; they remain program/administrative context rather than forcing a new layer.

| Constraint | Source |
|---|---|
| BAA supersedes Proposers' Day briefing details | §16; §15 transcript `37:35–37:43`; transcript summary |
| Joint TA1+TA2 integrated proposal; partial awards highly unlikely; teaming may split coordination/control/infra pieces | §12, §16; Q30, Q61, Q64 |
| TA3 prime may not even sub on TA1/TA2; TA3 performers excluded from TA1/TA2 teams; down-select end Phase 2 | §16; Q9, Q59, Q63, Q68, Q71 |
| PI/Co-PI cannot perform with more than one awardee; teams may apply to both TA1/TA2 and TA3 and work whichever selected; orgs may be on multiple TA1–TA2 teams | Q9, Q46, Q63, Q68, Q71 |
| Vendors as subs/teammates allowed; multiple organizations/multi-org teams acceptable (technical hybrid scope split to Q&A rows) | Q7 (first half), Q62 |
| Program starts as fundamental science program; three phases (9/15/12 months) | §16; §15; Q74 |
| DoW-relevant use cases required; TA3 general but implemented via specific use cases | Q34, Q55 |
| Proposal logistics, eligibility, funding, classifications, teaming guidance, etc. | Q1, Q9, Q20–Q23, Q33, Q40, Q48, Q57, Q78, Q88, Q104, Q105; BAA-deferred items |
