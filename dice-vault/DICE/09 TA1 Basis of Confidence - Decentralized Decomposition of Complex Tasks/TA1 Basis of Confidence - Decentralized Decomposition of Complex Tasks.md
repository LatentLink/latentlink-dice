---
title: "Basis of Confidence: Decentralized Decomposition of Complex Tasks"
slide: 11
section: "09 TA1 Basis of Confidence - Decentralized Decomposition of Complex Tasks"
source: "Proposers' Day slides, slide 11"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, ta1, evidence]
---

# Basis of Confidence: Decentralized Decomposition of Complex Tasks

## Three evidence areas

### 1. AgentNet: Decentralized Coordination outperforms scripted workflow-based multiagent systems

| BBH accuracy chart | Legend |
|---|---|
| ![BBH accuracy bar chart comparing REACT, MetaGPT, Aflow and AgentNet](assets/images/agentnet-bbh-accuracy-chart.png) | ![Legend: REACT, MetaGPT, Aflow, AgentNet](assets/images/agentnet-bbh-legend.png) |

*Slide source: Yang et al., "AgentNet: Decentralized evolutionary coordination for LLM-based multi-agent systems", 2025 (NeurIPS). Chart x-axis models shown on the slide: GPT-4o-mini and Qwen-turbo.*

### 2. Consensus mechanisms inspired by blockchain provide greater robustness against malicious agents

![MMLU performance chart comparing Debate, Vote and Consensus as malicious agents increase](assets/images/consensus-mmlu-performance-chart.png)

*Slide source: Chen et al., 2024 (ACM Turing Award Conference). MMLU: Massive Multitask Language Understanding benchmark.*

### 3. With mechanism design, agents can sustain equilibrium in resource acquisition tasks and co-operative behavior emerges

![Mechanism design overview: community of AI agents, resource sharing scenarios and collective outcomes](assets/images/mechanism-design-overview.png)

| Resource change — baseline condition | Resource change — newcomer perturbation |
|---|---|
| ![Resource change over months in the baseline condition](assets/images/mechanism-resource-change-baseline.png) | ![Resource change over months after a newcomer perturbation](assets/images/mechanism-resource-change-perturbation.png) |

*Slide source: Piatti et al., 2024 (NeurIPS).*

> **Slide caveat:** Decentralized coordination and consensus have limited scalability over simple missions such as resource acquisition.

> **Q&A clarifications:** `Q38` asks whether classical mechanism design's central auctioneer/planner conflicts with full decentralization; the answer is only the generic "diverse approaches are encouraged" plus a BAA pointer, not an endorsement. The program is not limited to ML-policy-based local rules (`Q10`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "There are a few data points that I wanted to share about why we believe this problem is something that can be solved. The first one has to do with ... an approach which does a more decentralized decomposition of tasks, and this is the AgentNet paper — look at the BAA for the exact reference ... What you will notice here is that it outperformed on some tasks many other different multi-agentic frameworks which were using workflows." — `[22:30–23:04]`

> "The second has to do with consensus, the plot in the middle. What you will notice is that even for LLM-based agents, it's possible to use consensus methods which are much more robust to false information injected in the network compared to what you would see with vote, debate and other simpler forms of aggregation." — `[23:04–23:22]`

> "The third is interesting, which has to do with these agents becoming better at reasoning enough to start responding to mechanism design. This was a paper where folks looked at agents trying to mine natural resources — think about fishing, mining — and typically ... [agents] are resource hogs. They prefer to really focus on the mission ... and acquire as much resources as they can. But what was noticed here is that with the right mechanism design you can make sure that if multiple agents are trying to do some resource mining then they do not run into ... tragedy of commons ... What was interesting is that ... when they introduced a completely new agent which had not been given these mechanism design system prompt directives, this agent also over time adapted and became well-behaving. So ... even for blackbox agents we can utilize their reasoning power to be able to somewhat control them to have them better coordinate with each other." — `[23:22–24:33]`

**What the transcript adds:**

- The evidence is intended as **basis of confidence** that the TA1 problem is tractable, not as proof that existing methods solve the DICE problem.
- AgentNet is cited as a decentralized task-decomposition approach outperforming workflow-based frameworks on some tasks; exact reference deferred to the BAA.
- Consensus is highlighted for robustness to **false information injected into the network**, compared with vote/debate/simpler aggregation.
- The mechanism-design result involves agents **mining shared natural resources**; the point is not to reproduce that task but to show that incentives can mitigate a **tragedy-of-the-commons** dynamic.
- The newcomer without mechanism-design prompts adapted toward cooperative behavior over time; the speaker treats this as a sign that blackbox agents' reasoning can be influenced toward coordination.

Full raw excerpt: [Section 09 transcript](assets/transcripts/transcript.md) (source lines 169–184, `22:30–24:33`).

## Engineering extraction

### Evidence signals

- **Decentralized decomposition** has shown advantage over scripted workflow-based multi-agent systems on some tasks (AgentNet, BBH chart).
- **Consensus methods** have shown better robustness than debate/vote under malicious or false information in LLM-agent experiments (MMLU chart).
- **Mechanism design** can sustain cooperative equilibrium in shared-resource tasks; behavior may generalize to new agents over time.

### Limitations and cautions

- The slide explicitly warns that decentralized coordination and consensus **have limited scalability over simple missions such as resource acquisition**.
- Examples use benchmarks/simple resource tasks; they do not establish success on complex DoW missions, long horizons, or 100K agents.
- Mechanism design evidence comes from the prompting/systems evaluated in the cited experiments; the speaker interprets blackbox responsiveness as promising but not guaranteed.
- These are candidate directions; the program still requires new methods and validation at scale.

### Open questions for a future engineering spec

- Which decentralized decomposition protocol properties transfer from AgentNet-like tasks to complex sustained missions?
- What attack model for false/malicious information is assumed, and how robust must consensus be?
- How does mechanism design/incentive structure translate into concrete agent interaction rules and verification?
- What prevents agents from gaming or exploiting mechanism design?
- How should "simple mission" versus complex mission be distinguished in evaluation?
- What evidence is needed to show scalability beyond benchmarks/resource acquisition?

### Implications for the future spec

- Treat **decentralized task decomposition**, **fault-tolerant consensus/information fusion**, and **mechanism/incentive design** as candidate mechanisms to evaluate — not as settled solutions.
- Include benchmark-style baselines AND mission-level tests that expose scalability limits of simple resource tasks.
- Specify evaluation for **robustness to false information** and for **cooperative equilibrium under shared resources/conflicting objectives**.
- Require evidence that coordination/consensus mechanisms still hold as agent count and mission complexity grow.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 11 — *Basis of Confidence: Decentralized decomposition of complex tasks* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 169–184, `22:30–24:33` |
| Images | [agentnet-bbh-accuracy-chart.png](assets/images/agentnet-bbh-accuracy-chart.png), [agentnet-bbh-legend.png](assets/images/agentnet-bbh-legend.png), [consensus-mmlu-performance-chart.png](assets/images/consensus-mmlu-performance-chart.png), [mechanism-design-overview.png](assets/images/mechanism-design-overview.png), [mechanism-resource-change-baseline.png](assets/images/mechanism-resource-change-baseline.png), [mechanism-resource-change-perturbation.png](assets/images/mechanism-resource-change-perturbation.png) |
