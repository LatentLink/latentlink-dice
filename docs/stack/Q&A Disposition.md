---
title: "DICE Q&A Disposition Index"
status: active
tags: [dice, stack, qa, disposition]
---

# DICE Q&A Disposition Index

All 114 questions from the DICE Q&A document reviewed against the stack mapping. Dispositions: `Mapped` (explicit/meaningful clarification used in stack), `Boilerplate/open` (generic response, not explicit endorsement), `BAA-deferred` (answer defers to BAA), `Program/admin` (eligibility, proposal logistics, teaming, funding, etc. — not a technical stack layer).

See [Coverage Matrix](<Coverage Matrix.md>) for layer assignments and [Missing Layers](<Missing Layers.md>) for governance/borderline review.

| Q# | Question (abbreviated) | Disposition | Stack mapping / note |
|---:|---|---|---|
| 1 | Are FFRDCs/UARC able to participate as performers? Please refer to the DICE BAA. | Program/admin | — |
| 2 | What is the nature of agents in the DICE scope? (1) autonomous robotic/embodied AI agents, eg heterogeneous drones … | BAA-deferred | — |
| 3 | What is the envisioned user interaction and control? The envisioned user interaction is primarily focused on high-l… | Mapped | See Coverage Matrix |
| 4 | How does DARPA intend to evaluate performer claims around “controlled emergence,” particularly with respect to meas… | Mapped | See Coverage Matrix |
| 5 | Does DARPA anticipate providing common simulation environments for DICE evaluation, or will performers primarily de… | Mapped | See Coverage Matrix |
| 6 | Given DICE’s emphasis on robust-to-compromise architectures and adversarial resilience, does DARPA anticipate align… | Mapped | See Coverage Matrix |
| 7 | The DICE framing contrasts decentralized self-organizing collectives with centralized orchestration approaches. Doe… | Mapped | `04`/`02` — hybrid ML+symbolic/formal accepted; multi-org teaming admin |
| 8 | Would a robotics perspective be within scope? Yes, a robotics perspective is within scope. Experiments with physica… | Mapped | See Coverage Matrix |
| 9 | Can PIs appear on multiple proposals? If you are PI on one submission, can you serve as co-PI on another? Yes, a PI… | Program/admin | — |
| 10 | When the solicitation talks about "simple local rules" yielding "robust global behavior," is DICE scoped to ML-poli… | Mapped | `02` — non-ML local-rule substrates allowed |
| 11 | Does "robust global behavior" require strict determinism (same initial conditions -> same trajectory), or does DICE… | Mapped | `06`/`05`/`07` — controlled emergence = bounded coherence/alignment, stochastic guarantees |
| 12 | Are proposers expected to develop the coordination substrate from scratch within DICE, or can proposers bring an ex… | BAA-deferred | — |
| 13 | When DICE talks about "robust to failure or compromise of individual agents" and resilience against "rogue" AI agen… | Mapped | See Coverage Matrix |
| 14 | Are we considering a fully decentralized setting or can we consider the possibility of having a high-level coordina… | BAA-deferred | Governance/open — autonomous commander delegation; BAA-deferred (see Missing Layers) |
| 15 | Does the program consider any specific adversarial models? Yes, the program considers several specific, albeit broa… | Mapped | See Coverage Matrix |
| 16 | Will government performers be selected for TEV&V (testing, evaluation, validation and verification) activities of t… | Program/admin | — |
| 17 | Is evaluation of proposed agent coordination/local inference techniques on physical autonomy platforms (e.g., UAVs/… | Mapped | See Coverage Matrix |
| 18 | Are there any restrictions on source/country of origin of open-source and third-party software that might be used i… | Mapped | See Coverage Matrix |
| 19 | Does the research involve Controlled Unclassified Information (CUI), or is it fundamental research? Please refer to… | Program/admin | — |
| 20 | Does the project require US citizenship/Permanent residents (for senior personnel and/or students)? Please refer to… | Program/admin | — |
| 21 | What is the funding size? Funding details will not be made available. | Program/admin | — |
| 22 | How many phases does the project have? How will the project be evaluated? Please refer to the DICE BAA. | Program/admin | — |
| 23 | Do all performers need to be US citizens/persons or only PIs/Co-PIs? For example, can I hire student research assis… | Program/admin | — |
| 24 | For DICE, is it in scope to adapt (fine-tune) AI models to improve performance in distributed agent coordination sc… | Mapped | See Coverage Matrix |
| 25 | Is it in scope to adapt / fine-tune AI models to better control scheming behaviors, strategic deception and misalig… | Mapped | See Coverage Matrix |
| 26 | For Phase I, should performers expect evaluations to focus primarily on benign decentralized coordination, or shoul… | Mapped | See Coverage Matrix |
| 27 | Will DICE distinguish between decentralized orchestration and decentralized governance? Specifically, will performe… | BAA-deferred | Governance/open — decentralized governance/authority/trust lineage; BAA-deferred (see Missing Layers) |
| 28 | For decentralized collectives that use adaptive or self-improving coordination mechanisms, should performers assume… | Mapped | See Coverage Matrix |
| 29 | Is it still within the program's scope if an agent spontaneously takes on the role of a coordinator resulting in a … | Boilerplate/open | `02` boilerplate/open — spontaneous coordinator role (see Missing Layers) |
| 30 | Can a team propose to more than one TAs, e.g., TA1+TA2, given that a method that addresses the program's challenge … | Mapped | See Coverage Matrix |
| 31 | DICE appears to avoid centralized orchestration while still recognizing the need to fuse partial, changing, and pot… | Mapped | See Coverage Matrix |
| 32 | Will GFE be provided for representative autonomous platforms, algorithms, or interfaces? No. DICE will use simulati… | Mapped | See Coverage Matrix |
| 33 | During the contracts intro presentation, the presenter commented that the program could be non-fundamental. However… | Program/admin | — |
| 34 | Should the application in the proposals be directly related to defense environment and war agents or it could be in… | Mapped | See Coverage Matrix |
| 35 | Will there be a formal RFA document explaining the requirements, timeline, etc.? The BAA is the formal solicitation… | Program/admin | — |
| 36 | Is there any interest in Human in the loop decentralized systems? E.g. it seems that particularly for DoW there is … | Mapped | See Coverage Matrix |
| 37 | Coordination relying solely on peer-to-peer coordination can place a huge burden on communication in large-scale mu… | Boilerplate/open | `02` boilerplate/open — hybrid local-centralization not explicit |
| 38 | Classical mechanism design often assumes a mechanism can aggregate information from all agents through a central au… | Boilerplate/open | `02` boilerplate/open — central auctioneer/mechanism design not explicit |
| 39 | For peer-to-peer coordination how is DICE establishing "scope" of agent communication? ie -> text / visual / touch … | Mapped | `01`/`04`/`07` — communication modalities described; TA3 defines input modalities |
| 40 | Are multiple awards to TA3 anticipated, or a single award? Please refer to the DICE BAA. | Program/admin | — |
| 41 | Should time constraints on decisions be considered as a criteria for the program. It is important to provide these … | BAA-deferred | — |
| 42 | Will the program provide LLM access to frontier models as that will be important for performers and can be a big so… | Mapped | See Coverage Matrix |
| 43 | Will there be constraints placed on the LLM number of parameters? There are no constraints on the number of paramet… | Mapped | See Coverage Matrix |
| 44 | Could you please provide a couple examples of relevant scenarios that would be simulated for the experiments? Pleas… | BAA-deferred | — |
| 45 | Could you please explain the types of heterogeneity you anticipate within the AI collectives under consideration? P… | BAA-deferred | — |
| 46 | Can a company bid on both TA-1/ TA-2 and TA-3 and then only work on the one selected? Yes. | Program/admin | — |
| 47 | By AI agents - are we limited to only LLM? That is no AI such as RL and programs of robotics? No, the program is no… | Mapped | See Coverage Matrix |
| 48 | Do the proposals need to be written in 12 pt? (both abstract and proposals)? Please refer to the DICE BAA. | Program/admin | — |
| 49 | Are remote attestation protocols in scope? Diverse approaches that meet program objectives are encouraged. Proposal… | Boilerplate/open | `06`/`09` — remote attestation; boilerplate/open |
| 50 | Over what time horizon must alignment be maintained? Hours, days, weeks? How many inference steps does this transla… | Mapped | See Coverage Matrix |
| 51 | What is the definition of an agent? To what extent agents have knowledge of each other? What is the bandwidth of co… | BAA-deferred | — |
| 52 | Are there specific use cases in mind? Like War-gaming, logistics, etc? Please refer to the DICE BAA. | BAA-deferred | — |
| 53 | In the context of adversarial attacks, do we expect robustness in terms of attacks on the network or on the local m… | Mapped | `06` — attack focus local models/info not network infrastructure |
| 54 | Is theoretical research on Emergent behavior in physical systems in scope? Diverse approaches that meet program obj… | Boilerplate/open | — |
| 55 | Will TA3 approaches require generalization, or can they be use case specific? The TA3 approach itself must be gener… | Mapped | See Coverage Matrix |
| 56 | Will compute for TA3 be available as GFE? Proposals should describe the team’s existing compute capability, access … | Mapped | `00`/`07` — compute/GFE budgeting clarification |
| 57 | Are subcontractors required to have a CAGE code? Please refer to the DICE BAA. | Program/admin | — |
| 58 | When would you aim to provide abstract feedback? Within 4 weeks of abstract submission. | Program/admin | — |
| 59 | Can an org sub on a TA1/TA2 proposal if they’re priming TA3 (with appropriate firewalls in place)? No. | Mapped | See Coverage Matrix |
| 60 | Team v team in phase 2 evaluation—could you define teams better? Two teams where both can achieve objective or one … | BAA-deferred | — |
| 61 | If a prime bid a TA1/TA2 combined proposal, would you award a partial TA1 or TA2? It is highly unlikely. The BAA is… | Mapped | See Coverage Matrix |
| 62 | Can a single proposer team include multiple model/agent vendors as subs or teammates, given the program’s emphasis … | Mapped | See Coverage Matrix |
| 63 | Can a single TA1 company be on multiple proposals? Yes, a single TA1 company can be on multiple proposals. The orga… | Program/admin | — |
| 64 | If TA1 + TA2 must be proposed together, can one team contribute mainly the infrastructure / coordination layer whil… | Mapped | See Coverage Matrix |
| 65 | Does DARPA want the local adapter to be vendor-agnostic by design, and would they view multi-vendor interoperabilit… | Mapped | See Coverage Matrix |
| 66 | For government purpose-rights requirements, how should teams handle cases where closed-model vendors restrict acces… | Mapped | `04`/`09` — closed-model purpose rights/internals; BAA pointer |
| 67 | In evaluation, will performers be expected to demonstrate portability across multiple underlying agent architecture… | Mapped | `04`/`07` — Phase-1 vendor portability assumptions |
| 68 | Can the same company participate on multiple teams aligned to different technical approaches or different underlyin… | Program/admin | — |
| 69 | What level of access to the agent is assumed for TA2 control in closed-model settings: API only, logits, traces, to… | Mapped | See Coverage Matrix |
| 70 | For TA1, how much of the score will depend on distributed coordination under degraded comms, versus purely simulate… | BAA-deferred | — |
| 71 | I understand TA3 performers cannot work on TA1/TA2. Can a team apply to both though and be selected as a performer … | Program/admin | — |
| 72 | Are all AI agents supposed to be able to communicate with each other? No. The BAA explicitly assumes a sparse commu… | Mapped | `01` — sparse communication model |
| 73 | Are all agents aware of the capabilities of other agents? No. Agents have partial observability and are not aware o… | Mapped | `03`/`01` — partial observability/no full collective-state awareness |
| 74 | What is the expected TRL at program completion? Is this a science program (TRL 2–3) or a technology demonstration p… | Mapped | See Coverage Matrix |
| 75 | Is LLM inference in scope for each agent in this environment? Yes. The use of modern AI models such as (but not lim… | Mapped | See Coverage Matrix |
| 76 | Is the assumption that individual agents in the simulated or real-world environment will have access to a frontier … | Mapped | `04` ↔ `01`/`02` boundary — agent architecture and comms constraints uncoupled |
| 77 | Regarding the numbers of agents mentioned across the three phases: do these numbers correspond to the evaluation se… | Mapped | See Coverage Matrix |
| 78 | Regarding team size: do you have any guidance on the preferred size of proposal teams? More specifically, how small… | Program/admin | — |
| 79 | Since DICE focuses on local control and peer-to-peer coordination, we wonder if the AI agents themselves will be pr… | Mapped | See Coverage Matrix |
| 80 | Can you provide further clarifications on the attack model with respect to the resilience objectives? For example, … | Mapped | See Coverage Matrix |
| 81 | Is the program about embodied AI agents? I.e., is the goal here to coordinate a team of physical agents or a team o… | BAA-deferred | — |
| 82 | I understand that in the long term the goal is to coordinate heterogeneous teams. However, even the coordination of… | Mapped | See Coverage Matrix |
| 83 | Can you give an example of a task that we want the team to solve? It may provide useful guidance on proposed approa… | BAA-deferred | — |
| 84 | What is the threat model in terms of adversarial capabilities and interactions? Can we assume a specific one? Pleas… | BAA-deferred | — |
| 85 | What are the input modalities of each agent? Can we choose it? Does it have to be generic? The input modalities wil… | Mapped | See Coverage Matrix |
| 86 | What kind of agent should we consider? Is it only LLM? Can it be generic? What about tasks? Please refer to the DIC… | BAA-deferred | — |
| 87 | Is the size of the interaction between agent important? What about robustness of the encoded data, and the time the… | Boilerplate/open | `01` — message size/encoding robustness/channel occupancy |
| 88 | What will be the proposal format requested by DICE? Will it be a traditional written proposal (vs video or in-perso… | Program/admin | — |
| 89 | Given the scale in terms of number of agents and interactions envisioned for this program, will hardware infrastruc… | Mapped | See Coverage Matrix |
| 90 | Should human input be considered during the decentralized planning phase beyond specifying the initial goal? The go… | Mapped | See Coverage Matrix |
| 91 | Can you clarify the timeline for TA3? When should the simulation environment be ready for TA1&2 evaluation? Also, c… | Mapped | See Coverage Matrix |
| 92 | Would you consider the approaches (models, ideas, solutions) to make the agents have “complementary” representation… | Mapped | `05`/`04` — complementary representations in scope |
| 93 | The centralized teams perform better when the missions (tasks, workflows) are well understood. Given that, what is … | Mapped | Governance/open — organizational roles/authority delegation; BAA-deferred (see Missing Layers) |
| 94 | Would agents be learning about other agents, and if so, would concepts of imitation or “learning / assembling the b… | Mapped | `05`/`04` — agents learning about other agents/imitation in scope |
| 95 | Should we assume that agents’ skills are “fixed”, i.e., that underlying “agent models” (LLMs, foundational cross-mo… | Mapped | `04`/`03`/`05` — fixed models; learning via adaptor-controlled memory |
| 96 | Will DICE utilize existing DoW HPC resources for offerers to use or will proposals need to address HPC needs? If us… | Mapped | See Coverage Matrix |
| 97 | Does DICE want to consider unreliable communications, comms-limited or comms- denied environments? Yes. | Mapped | See Coverage Matrix |
| 98 | Some tasks are best solved by multiple agents self-selecting out of a swarm and coordinating together. Does DICE wa… | Mapped | See Coverage Matrix |
| 99 | When you say a “low-fidelity simulation environment,” do you mean environments such as Isaac Sim, or reduced-order … | Boilerplate/open | — |
| 100 | For TAs, Phase 1 focuses on Physical+Social and Phases 2 and 3 focus on Physical+Social+Cyber. What does each of Ph… | BAA-deferred | — |
| 101 | Related to the simulation domains, is “social” (on TA3 slide but not indicated on the schedule chart) considered an… | BAA-deferred | — |
| 102 | Can you please clarify how you envision the evolution of different simulation domains from phase 2 to phase 3? For … | BAA-deferred | — |
| 103 | Are there example and papers relevant to TA3 which will help us understand better what DICE is looking for? Yes, th… | Mapped | `07` — BAA cites relevant TA3 papers |
| 104 | Are industry-academia collaborations required? No. | Program/admin | — |
| 105 | Will a list of attendees be made public to encourage collaboration? Yes. | Program/admin | — |
| 106 | Would Darpa allocate funding and/or resources for computation? What would be the amount, since the large number of … | Mapped | See Coverage Matrix |
| 107 | What modalities do you envision/require for the foundational models/agents? LLMs, VLMs, MMLMs? The BAA envisions a … | Mapped | See Coverage Matrix |
| 108 | I assume that the agents collaborate, communicate and interact to plan and also execute actions in the simulated wo… | Mapped | See Coverage Matrix |
| 109 | What scenarios are in scope, e.g. scenarios with a single overall goal, or requirement for multiple (sub) goals? Pl… | BAA-deferred | — |
| 110 | Is the whole multi-agent system envisioned to collaborate as a single group in executing the mission or is it requi… | BAA-deferred | — |
| 111 | Are DICE distributed agents foundational pretrained models, eg LLMs, VLMs or agents that are distributed but perfor… | BAA-deferred | — |
| 112 | Are agents engaged in planning only or planning and execution in simulations? Please refer to the DICE BAA. | BAA-deferred | — |
| 113 | Could DICE agents be mixtures of foundational pretrained models, and agents whose individual reasoning is based on … | Mapped | `04`/`02`/`05` — mixed pretrained + analytic agents allowed |
| 114 | What sensors are these agents supposed to have e.g. vision, actuation? The agents' sensors and actuators will be ab… | Mapped | See Coverage Matrix |
