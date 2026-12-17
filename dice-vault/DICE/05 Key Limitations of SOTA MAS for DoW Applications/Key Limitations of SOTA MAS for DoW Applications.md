---
title: "Key Limitations of SOTA MAS for DoW Applications"
slide: 7
section: "05 Key Limitations of SOTA MAS for DoW Applications"
source: "Proposers' Day slides, slide 7"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, limitations]
---

# Key Limitations of SOTA MAS for DoW Applications

## Three limitations

### Limited Scalability

![Chart showing MAS performance degradation as task complexity and number of agents grow](assets/images/limited-scalability-chart.png)

*MAS struggles for tasks that need more specialized agents and steps. Slide citations: Ren et al., 2025 (arXiv); Hagele et al., 2026 (arXiv).*

### Poor Adaptability

![Box plots comparing SAS and MAS on structured finance tasks and unstructured PlanCraft tasks](assets/images/poor-adaptability-chart.png)

*MAS struggles on tasks needing adaptation to the environment. Structured tasks with known workflows show a substantial gain (`+81%` in the finance comparison); unstructured, evolving tasks show a large degradation (`-50%` in the PlanCraft comparison). Slide citations: Kim et al., 2025 (arXiv); performance across 9 SOTA LLMs (GPT, Gemini and Claude families).*

### Lack of Resilience

![Chart showing infected agents spreading rapidly as the number of total agents increases](assets/images/lack-of-resilience-chart.png)

*Compromise of a single agent cascades and infects the entire MAS. Slide citation: Lee et al., 2024 (arXiv).*

## Underlying fundamental bottlenecks

- The attention mechanism's quadratic complexity limits input context length
- Centralized coordination complexity hinders scaling to more agents and interactions
- Centralized control impedes rapid adaptation of agents
- Autoregressive training encourages hallucination when information is ambiguous or contradictory

> **Q&A clarifications:** The adversarial focus is attacks on local models and the information they receive, not underlying network infrastructure (`Q53`); resilience is in scope at policy, substrate, and instrumentation levels (`Q13`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "Now the centralized orchestration — which could be centralized because of presence of workflows or it could be in terms of architecture because you have debate or some Reddit-style forum or you have a central planner — all of them have three common weaknesses, limitations. The first one is scalability." — `[08:38–08:59]`

> "Let me dive a little bit deeper into what scalability means here because it's not just the number of agents — you can imagine a browsing task and you can have a million agents go and do browsing and come back and pull their solutions. That's not what we think as large scale mission. Defining what mission complexity metric should be that measures scalability accurately will actually be one of the research challenges in the evaluation component." — `[08:59–09:24]`

> "As the number of agents grows, as the complexity of the task grows, the benefit of using multi-agentic systems — the performance of multi-agentic systems — actually deteriorates. That's across different foundation models, across different orchestration frameworks, and the current limit I would say would be something around 50 to 100 depending on what exactly is the task that you're looking at. DICE ... is trying to go four orders of magnitude beyond the current state-of-the-art by the end of the program." — `[10:13–10:44]`

> "When you have unstructured tasks — Minecraft, any kind of game environment that is evolving — then actually using multiple agents becomes much worse, and the reason is obvious: the overhead of coordination takes away the advantage that you have now [with] multiple agents." — `[11:32–11:41]`

> "If you compromise one agent, then very quickly that agent can actually end up infecting every other agent in the network. ... As the multi-agent system becomes larger, very rapidly this infection spreads and more and more agents get compromised. And these limitations are not fleeting weaknesses that can go away just through engineering. They are backed by fundamental limitations of the way we train these models, the way we build these agents and how we organize them into multi-agentic systems. And that's why DICE as a fundamental research program is looking for foundationally new methods to be able to build these multi-agent systems." — `[11:47–12:30]`

**What the transcript adds:**

- The three limitations apply across **all centralized orchestration forms**: workflow-based orchestration, debate/forum-style architectures, and central-planner orchestration.
- **Scalability is not just agent count:** a "browsing" task with millions of independent agents returning answers does not count as a large-scale mission.
- Defining a **mission complexity metric** that accurately measures scalability is itself a research challenge in the evaluation component.
- The speaker's intuitive scalability metrics include:
  - number of agents
  - number and **density** of interactions between agents (not independent agents only returning answers)
  - task-graph-derived measures such as its diameter (suggested as a possibility)
- Current literature has mostly measured only number of agents and interactions.
- The current practical limit is roughly **50–100 agents**, depending on task; DICE aims to go **four orders of magnitude beyond** current state of the art by the end of the program.
- Structured tasks with known workflows can benefit from MAS (around **81% improvement** in the finance example), while unstructured/evolving tasks degrade because **coordination overhead** outweighs the multi-agent advantage.
- Compromise spreads through the network; **larger MAS infect more rapidly** from a single initially infected agent.
- The limitations stem from how models are trained, how agents are built, and how MAS is organized — described as **fundamental**, not fleeting engineering gaps.

Full raw excerpt: [Section 05 transcript](assets/transcripts/transcript.md) (source lines 63–92, `08:38–12:30`).

## Engineering extraction

### Problem signals

- **Scalability:** current MAS performance deteriorates as the number of agents and task complexity grow; practical scale is limited to roughly 50–100 agents depending on task.
- **Adaptability:** MAS gains depend on structured tasks and known workflows; unstructured/evolving environments can turn multi-agent coordination into a net loss due to coordination overhead.
- **Resilience:** compromise of one agent cascades through the network and rapidly infects more agents as MAS size grows.
- **Centralized orchestration assumptions fail:** workflows, preprogrammed interactions, debate/forum architecture, or a central planner all share these weaknesses.

### Mission complexity and evaluation requirements

- Scalability must be evaluated with a **mission complexity metric** that goes beyond agent count and raw interaction count.
- Candidate dimensions raised: number of agents, interaction count/density, task-graph properties (e.g., diameter), and whether agents genuinely depend on each other's work rather than acting independently.
- Evaluation must include both **structured/workflow tasks** and **unstructured/evolving tasks** to expose the adaptability gap.
- Resilience evaluation must include compromise propagation from an initially compromised agent as system size grows.

### Constraints and design concerns

- Coordination overhead must not erase the benefit of multiple agents in unstructured environments.
- Centralized coordination and centralized control are identified as scaling and adaptation bottlenecks.
- Attention's quadratic context cost constrains long-context designs.
- Ambiguous or contradictory information interacts with autoregressive training to encourage hallucination.
- Limitations are not assumed to be solvable by incremental engineering alone; the program seeks foundationally new methods.

### Open questions for a future engineering spec

- How is **mission complexity** formally defined and measured?
- What counts as an interaction, and how is interaction density/sparsity quantified?
- What are the quantitative scaling targets beyond the 50–100 current limit? (program-level metrics are given later)
- How is coordination overhead measured separately from mission performance?
- What containment/isolation properties prevent one compromised agent from infecting the collective?
- What guarantees are needed against hallucination under ambiguous or contradictory information?
- How should the system delineate tasks where MAS is beneficial from tasks where a single agent is better?

### Implications for the future spec

- Specify a **scalability evaluation model** tied to mission complexity, interaction density, and task-graph structure — not agent count alone.
- Require explicit treatment of **coordination overhead** and adaptation cost in changing environments.
- Treat **compromise propagation** as a first-class failure mode with measurable containment expectations.
- Address **centralized coordination/control bottlenecks** and **ambiguous-input hallucination** as structural constraints.
- Use current centralized MAS as a baseline to beat, while expecting fundamentally new coordination/control methods for DoW missions.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 7 — *Key Limitations of SOTA MAS for DoW Applications* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 63–92, `08:38–12:30` |
| Images | [limited-scalability-chart.png](assets/images/limited-scalability-chart.png), [poor-adaptability-chart.png](assets/images/poor-adaptability-chart.png), [lack-of-resilience-chart.png](assets/images/lack-of-resilience-chart.png) |
