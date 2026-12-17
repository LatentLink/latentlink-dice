---
title: "DICE Q&A Clarifications"
source: "../sources/programs-dice-q-a.pdf"
status: synthesized
tags: [dice, qa, clarifications]
---

# DICE Q&A Clarifications

Synthesis of the DICE Questions and Answers document based on Broad Agency Announcement `HR0011260010` (posted to SAM.gov June 10, 2026). Many Q&A responses defer to the BAA; those administrative or deferred items are summarized at the end rather than reproduced.

Reference: [programs-dice-q-a.pdf](../sources/programs-dice-q-a.pdf) · Back to [[DICE/Home|DICE Home]].

> **How to read answers:** Some answers are **explicit** (Yes/No/specific constraint); some are **generic boilerplate** ("Diverse approaches that meet program objectives are encouraged. Please refer to the DICE BAA."); and some **defer entirely to the BAA**. Treat generic boilerplate as non-endorsement, not explicit acceptance or rejection. Examples of boilerplate-only responses include `Q29` (agent spontaneously taking coordinator role), `Q37` (hybrid locally-centralized/globally-decentralized), `Q38` (central auctioneer/planner in mechanism design), `Q49` (remote attestation), `Q54` (emergent behavior in physical systems), `Q87` (interaction size/data robustness), and `Q99` (low-fidelity simulation assumptions). `Q39`, `Q78`, `Q80`, and `Q82` add only that proposals should describe assumptions.

## Human role and autonomy

- Envisioned user interaction is primarily **high-level mission assignments**; the agent system then autonomously manages execution details. (`Q3`)
- The goal is an autonomous collective that operates **without continuous human intervention** after the initial mission is assigned by the human user. (`Q90`)

## Controlled emergence, assurance, and resilience

- DARPA intends to evaluate **controlled emergence** through a structured, metric-driven TA3 Test & Evaluation process, primarily based on measurable outcomes of collective performance. (`Q4`)
- DICE expects **stochastic convergence with statistical guarantees**, not strict determinism. “Controlled” means maintaining mission alignment and role coherence **within certain bounds**, not forcing a single, predictable outcome. (`Q11`)
- Resilience is a key research component; DARPA anticipates continued alignment with existing assurance/security frameworks (the question cited NIST AI RMF and Zero Trust as examples). (`Q6`)
- Resilience is in scope at **all levels**: policy-level (routing around compromised agents), substrate-level (coupling rules tolerating adversarial inputs), and instrumentation-level (measurement layer detecting/adapting). (`Q13`)
- For adaptive/self-improving coordination mechanisms, proposals may state assumptions needed by their technical approach, including supported attack models. (`Q28`)

## Adversarial model

- DARPA considers several specific, albeit broad, adversarial models focused on **manipulating information and behavior**. (`Q15`)
- The adversarial focus is on attacks targeting **local models and the information they receive**, not attacks on underlying network infrastructure. (`Q53`)
- Proposals are encouraged to address all key technical challenges in the relevant TA and to describe assumptions, including the attack model. (`Q80`)

## Communication, observability, and adaptation

- Explicit **sparse communication model**: agents do **not** communicate with everyone. (`Q72`)
- Agents have **partial observability** and are not aware of the full state of the collective. (`Q73`)
- Unreliable, communications-limited, or communications-denied environments are in scope. (`Q97`)
- Coordinated subtasking — e.g., agents self-selecting out of a swarm and coordinating together — is in scope. (`Q98`)
- A non-orchestrating capability-state fusion layer (discovering next relevant/eligible capabilities as mission conditions evolve) is in scope; teaming with coordination/control organizations is encouraged. (`Q31`)
- `Q37` (hybrid locally-centralized/globally-decentralized) and `Q38` (classical mechanism design with a central auctioneer/planner vs fully decentralized) received only the generic “diverse approaches are encouraged” response and a BAA pointer. DARPA did **not** explicitly rule these in or out; treat as open/BAA-dependent and do not let them override TA1's “only peer-to-peer interaction” requirement.
- Agents may be heterogeneous and the architecture of individual agents and inter-agent communication constraints are not directly coupled; both are determined by the use case. (`Q76`)
- Complementary representations (different agent representations that are jointly coherent) are in scope. (`Q92`)
- Agents' self-assessment about other agents' representations/uncertainties on which they depend is in scope. *(unnumbered question following Q93)*
- Agents learning about other agents, imitation, and assembling behaviors from other agents are in scope. (`Q94`)
- An agent spontaneously taking on a coordinator role (resembling centrally coordinated MAS) was answered only with the generic “diverse approaches” response (`Q29`).

## Heterogeneity, models, and adaptor

- TA1 coordination methods must support **heterogeneous agents provided by TA3**; TA2 control methods must also support those heterogeneous agents. (`Q24`, `Q25`)
- The program is **not limited to LLMs**: agents could use VLMs/VLAs; the program aims to build an adaptor supporting heterogeneous agents, and proposals may describe adaptor-interface assumptions. (`Q47`)
- The use of modern AI models (including but not limited to LLMs, VLMs, and VLAs) as the **“brains” of each agent is a foundational premise** of the program. (`Q75`)
- The BAA envisions a **mix of modalities**. (`Q107`)
- AI agents themselves are provided by the **TA3 T&E performer**, not built by TA1/TA2 teams. (`Q79`)
- No constraints are placed on the number of parameters of models used. (`Q43`)
- The local adapter should be **vendor-agnostic by design**, and multi-vendor interoperability is viewed as a strength in evaluation. (`Q65`)
- For **closed-model** TA2 control, access is assumed limited to what is available through standard agentic frameworks, **not deep internal states**; proposals should state assumptions. (`Q69`)
- Underlying agent models (LLMs, foundational cross-modal models, NNs) are **fixed**; agents can learn, for example, via memory controlled by the adaptor. (`Q95`)
- No additional program-specific restrictions apply to source/country of origin of open-source/third-party software beyond generally applicable rules. (`Q18`)
- Multi-organization teams and hybrid technical approaches (e.g., statistical ML plus symbolic/formal reasoning) are acceptable if they meet program objectives; mixtures of pretrained models and analytic methods are allowed. (`Q7`, `Q113`)
- The program is not scoped only to ML-policy-based agent rules; diverse scientific approaches are encouraged. (`Q10`)
- Portability across vendors in Phase 1: proposals should describe assumptions on their technical approaches; the program aims at supporting heterogeneous agents. (`Q67`)

## Evaluation, simulation, and phases

- DARPA will provide a **common simulation environment** developed and managed by dedicated **TA3 performer(s)**, not TA1/TA2 performers (`Q5`); open-source simulator tools are encouraged (`Q91`).
- **Phase 1** evaluations focus primarily on **benign decentralization**; **Phase 2** is where adversarial robustness is the main focus. (`Q26`)
- The agent-count numbers across phases **directly correspond to the scale of formal evaluation settings** in each phase. (`Q77`)
- Time horizon for alignment is specified in **inference steps**, not clock time; the goal is increasingly long/complex missions. (`Q50`)
- Planning **and execution** in the simulated world are both required. (`Q108`)
- Sensors and actuators are abstract and defined by the simulation environment; input modalities are defined by the TA3 performer. (`Q114`, `Q85`); proposals should describe supported modalities (`Q39`).
- Robotics perspective is in scope, but **physical platforms, real-world experiments, and hardware acquisition are out of scope**; no physical platforms, algorithms, interfaces, or compute are provided as GFE. (`Q8`, `Q17`, `Q32`, `Q42`)
- The TA3 approach must be general enough to support program goals but is implemented through specific **DoW-relevant use cases**; the use case must be DoW-relevant. (`Q55`, `Q34`)
- TA3 simulation environment **could include simulating human agents**. (`Q36`)
- `Q29` (emergent coordinator role) and `Q82` (homogeneous-agent assumptions) are answered only by generic diverse-approaches/describe-assumptions responses.

## Compute and program constraints

- The program starts as a **fundamental science program**. (`Q74`)
- No GFE for compute: proposals should describe existing compute capability/access and budget additional compute cost without assuming GFE. (`Q42`, `Q56`, `Q89`, `Q96`, `Q106`)
- For closed models, the program expects heavy use of **versions that are not the most recent release**, because supporting model heterogeneity is a key goal; for open-weight models, proposers are encouraged to review efficient agentic inference frameworks and small reasoning models. (`Q42`, `Q56`, `Q89`, `Q96`, `Q106`)
- A single proposal must cover **both TA1 and TA2** (`Q30`); partial TA1 or TA2 awards are highly unlikely and the BAA treats TA1+TA2 as a single integrated effort (`Q61`); teaming can split infrastructure/coordination and control pieces (`Q64`).
- A TA3 prime may **not even sub** on TA1/TA2, firewalls notwithstanding (`Q59`); TA3 performers cannot be part of any TA1/TA2 team (`Q9`, `Q63`, `Q68`, `Q71`); the planned down-select is at the end of Phase 2 (`Q9`, `Q63`).
- A PI/Co-PI cannot perform with more than one awardee (`Q9`). Teams may apply to both TA1/TA2 and TA3 and work on whichever they are selected for (`Q46`, `Q71`); an organization may be part of multiple TA1–TA2 teams (`Q63`, `Q68`).
- A single proposer team may include multiple model/agent vendors as subs or teammates. (`Q62`)
- Government performers are expected to assist with complementary TEV&V activities such as DoW-relevance of use cases. (`Q16`)
- Industry-academia collaboration is not required (`Q104`); the BAA provides no guidance on teaming (`Q78`); attendee list will be made public (`Q105`).

## Unresolved tensions / open questions

- **Fixed models vs fine-tuning:** `Q95` states underlying agent models are fixed and learning can occur via adaptor-controlled memory. `Q24` (fine-tuning for coordination) and `Q25` (fine-tuning for control/deception/misalignment) were answered only with the generic “diverse approaches encouraged” and a requirement to support heterogeneous TA3-provided agents — they do not explicitly resolve whether fine-tuning is expected or allowed. Treat as open/BAA-dependent.
- **Sparse communication vs local centralization:** `Q72` explicitly assumes sparse communication (not all-to-all), while `Q37` asks about hybrid locally-centralized/globally-decentralized designs and received only a boilerplate answer; the boundary remains open.
- **Common simulation environment vs low-fidelity assumptions:** `Q5` says DARPA provides a common TA3-managed simulation environment, while `Q99` (low-fidelity-simulator assumptions) received only a generic "describe assumptions" response; assumptions about simulation fidelity still need clarification/BAA reading.
- **Emergent hierarchy:** `Q29` asks whether an agent may spontaneously become a coordinator, producing a centrally coordinated-looking MAS; the answer is generic, leaving the line between emergent coordination and prohibited central orchestration unclear.

## Key verbatim answers

> “DICE expects stochastic convergence with statistical guarantees, not strict determinism. The notion of ‘controlled’ is about maintaining mission alignment and role coherence within certain bounds, not always forcing a single, predictable outcome.” — `Q11`

> “DARPA will provide a common simulation environment. This environment will be developed and managed by the dedicated TA3 performer(s), not the TA1/TA2 research performers.” — `Q5`

> “Phase 1 evaluations will focus primarily on benign decentralization, with adversarial robustness being the main focus of Phase 2.” — `Q26`

> “The BAA specifies the time horizon in terms of inference steps, not clock time. The goal is to sustain alignment over increasingly long and complex missions.” — `Q50`

> “For closed-model settings, the BAA assumes access is limited to what is available through standard agentic frameworks, not deep internal states.” — `Q69`

> “No. The BAA explicitly assumes a sparse communication model where agents do not communicate with everyone.” — `Q72`

> “No. Agents have partial observability and are not aware of the full state of the collective.” — `Q73`

> “The use of modern AI models such as (but not limited to) LLMs, VLMs, and VLAs as the ‘brains’ of each agent is a foundational premise.” — `Q75`

> “The underlying models (LLMs, foundational cross-modal models, NNs) are fixed. Agents can learn, for example, via memory that can be controlled by the adaptor.” — `Q95`

## Deferred to BAA / administrative

Many questions are answered only by “please refer to the DICE BAA” or concern proposal logistics: eligibility (FFRDCs/UARC, citizenship, CAGE codes), funding amounts and award counts (`Q21` funding details not made available), proposal formatting/abstract feedback (`Q58` abstract feedback within 4 weeks), exact agent/task definitions, specific attack models, scenario examples and domain definitions, team-v-team details, and classifications such as CUI/fundamental research. Some answers point to the BAA for concrete material: `Q66` points to example technical approaches for closed-model agents; `Q103` says the BAA provides a list of citations highly relevant to TA3 concepts. Consult the BAA directly.

## Where these clarifications are reflected in section notes

Q&A clarification callouts appear in all 16 section notes (01–16). See [[DICE/Home|DICE Home]] for the ordered section index.
