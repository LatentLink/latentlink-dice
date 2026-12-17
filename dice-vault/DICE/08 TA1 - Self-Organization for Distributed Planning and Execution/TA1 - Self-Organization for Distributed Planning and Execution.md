---
title: "TA1: Self-Organization for Distributed Planning and Execution"
slide: 10
section: "08 TA1 - Self-Organization for Distributed Planning and Execution"
source: "Proposers' Day slides, slide 10"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, ta1, planning, self-organization]
---

# TA1: Self-Organization for Distributed Planning and Execution

**TA1 objective:** Develop a peer-to-peer coordination protocol for distributed decomposition of missions into tasks for each agent, and automated adaptation to misinformation and failure/compromise of agents.

![TA1 diagram: mission decomposition into local decisions, emergent global task decomposition, adaptation, metrics, and elements/agents to system/collective transition](assets/images/ta1-planning-diagram.png)

*Original slide diagram: mission M is decomposed through local decisions into an emergent global task decomposition, with adaptation when tasks or agents change.*

### Diagram annotations

- **Local-decision callout:** "For mission M, other agents are doing T1, T2 and T3. I can do T4 that will use output of T1. Rest of the collective needs to perform T'."
- **No-task legend:** `⊥ : no task`.
- **Adaptation panel:** shows a red re-composition arrow and a new red task node (`T6`), illustrating the adapted decomposition.

## Slide text

### Elements/Agents → System/Collective

- **Elements/Agents:** local interaction/control; partial view/observability
- **System/Collective:** scalable; adaptive

### Metrics

- # of agents
- # of interactions
- # of failures and compromises
- Mission Success Rate (MSR)
- Time to recover to original MSR

### Challenges: Scalability and Adaptability

- Scalable distributed task planning with only peer-to-peer interaction
- Adapt to agent failures or compromises and prevent propagation of corrupted information

### Candidate approaches listed on the slide

- Distributed Auction through Message Passing¹
- Multi-agent Reinforcement Learning²,³
- Byzantine fault-tolerant consensus⁴
- Game-theoretic mechanism design⁵

*Slide citations: ¹ Wang et al., 2025 (arXiv); ² Liu et al., 2025 (arXiv); ³ Koops et al., 2024 (arXiv); ⁴ Chen et al., 2024 (ACM Turing Award Conference); ⁵ Piatti et al., 2024 (NeurIPS).*

> **Q&A clarifications:** TA1 coordination methods must support heterogeneous agents provided by TA3 (`Q24`; see also `Q79`); not only ML-policy-based local rules are in scope (`Q10`); `Q37` (hybrid locally-centralized) and `Q38` (central auctioneer/mechanism design) were answered only with the generic "diverse approaches encouraged" response and a BAA pointer — not explicit endorsements, and they must not override TA1's "only peer-to-peer interaction" requirement; coordinated subtasking/self-selected subteams are in scope (`Q98`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "TA1 ... is focused on self-organization and ... distributed planning [and] fusion of information. ... There are some candidate approaches that we have seen which could fit well into this particular TA1. But I will emphasize ... the candidate approaches that I've listed are methods that already exist. And if the methods that already exist were sufficient, why would we be doing this program? ... All the candidate approaches ... are just to be able to explain the problem. It's not that we believe that they are sufficient. It is possible that they could be extended to be able to solve the problem but definitely as they are today they have limitations." — `[19:23–20:21]`

> "Here for example we have a distributed auction. You could start with a process where you get a mission and then this mission gets broadcast to some of the nodes and each node comes up with a bid saying that ... this is the role and the task I could possibly do and this is the cost that I will have, and then you could have iterations of message passing through the network that will eventually converge and say ... this is the right decomposition of the mission that different agents can possibly do. And then if there's a perturbation — something goes bad with the network itself or the environment has a disruption — then you could have this auction process be restarted locally where you look at the subtask which now will fail and you do a re-composition of that based on the auction." — `[20:21–21:09]`

> "Multi-agent reinforcement learning — there's a lot of work there. But it's at much smaller scale. Everything that we have seen currently has been less than 100 agents. If you can get to 100,000 agents using multi-agent reinforcement learning definitely it would be a promising approach." — `[21:09–21:27]`

> "There are methods to be able to fuse information more robustly in presence of contrary information that could be applicable here — consensus methods. ... [There are also] game theoretic methods because as these models [have become] better at reasoning they do seem to react to mechanism design." — `[21:27–21:50]`

> "The way we'll look at TA1 and evaluate it is across the metrics which measure scalability and adaptability. So the number of agents, number of iterations of communication between them would help us measure scalability, but ... we need a better metric about how complex missions are ... Then we will introduce perturbations both externally as well as within the network and then see how quickly the network can adapt and be able to get back to its original performance. That will be the way that we will look at measuring adaptability." — `[21:50–22:21]`

**What the transcript adds:**

- Candidate approaches are **illustrative of the problem**, not asserted to be sufficient; existing methods have limitations and may only be starting points.
- **Distributed auction** is described as mission broadcast → node bids (role/task/cost) → iterative message passing → decomposition; on perturbation, restart **locally** on the failing subtask and recompose.
- **MARL** is noted as much smaller scale (so far `<100` agents); reaching `100,000` would be promising.
- **Consensus** and **game-theoretic mechanism design** are mentioned as relevant directions (robust fusion under contrary information; models responding to mechanism design).
- Scalability is evaluated via number of agents and communication iterations, but a better **mission complexity** metric is needed.
- Adaptability is evaluated by introducing perturbations externally and within the network and measuring **speed of recovery to original performance**.

Full raw excerpt: [Section 08 transcript](assets/transcripts/transcript.md) (source lines 145–168, `19:17–22:21`).

## Engineering extraction

### TA1 requirements

- Provide a **peer-to-peer coordination protocol** for distributed mission decomposition into agent tasks.
- Operate with **only peer-to-peer interaction**; no centralized planner assumed.
- Agents have **partial view/observability** and make **local interaction/control** decisions.
- Automatically **adapt to agent failures and compromises**.
- **Prevent propagation of corrupted information**.
- Deliver collective **scalability and adaptability**.

### Evaluation signals and metrics

| Metric | Purpose on slide |
|---|---|
| # of agents | Scale dimension |
| # of interactions / communication iterations | Scale/interaction dimension; mission complexity needs stronger metric |
| # of failures and compromises | Resilience / fault exposure |
| Mission Success Rate (MSR) | Mission performance |
| Time to recover to original MSR | Adaptability after perturbation |

- Evaluation should include **external perturbations** and **within-network perturbations** (failures/compromises), measuring recovery to original performance.
- Mission complexity metric beyond agent count is called out as an open evaluation need.

### Candidate approaches (for context, not mandated)

- Distributed auction through message passing
- Multi-agent reinforcement learning
- Byzantine fault-tolerant consensus
- Game-theoretic mechanism design

These are existing methods with acknowledged limitations; DICE expects possible extensions or new methods.

### Open questions for a future engineering spec

- How is a mission formally decomposed into tasks/roles, and how is that representation shared peer-to-peer?
- How does an agent detect failure, compromise, or corrupted information in the network?
- What must be true to prevent corrupted information from propagating?
- What constitutes a perturbation, and how is recovery time measured against MSR?
- How is mission complexity defined beyond agent count and interaction count?
- What peer-to-peer message/interaction model is assumed (scale, sparsity, latency)?
- How should candidate approaches be evaluated or combined, without locking in a solution?

### Implications for the future spec

- Define the **distributed planning/decomposition protocol contract** and its local decision model.
- Specify **adaptation and containment behavior** for failures, compromises, and misinformation as core TA1 functions.
- Make **MSR, recovery time, failure/compromise counts, and mission complexity** first-class evaluation interfaces.
- Treat candidate approaches as baselines/starting points; do not overfit the spec to any one mechanism.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 10 — *TA1: Self-organization for distributed planning and execution* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 145–168, `19:17–22:21` |
| Images | [ta1-planning-diagram.png](assets/images/ta1-planning-diagram.png) |
