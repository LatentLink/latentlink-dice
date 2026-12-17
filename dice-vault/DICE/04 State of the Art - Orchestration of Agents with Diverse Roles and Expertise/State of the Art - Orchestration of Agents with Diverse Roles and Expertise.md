---
title: "State of the Art: Orchestration of Agents with Diverse Roles and Expertise"
slide: 6
section: "04 State of the Art - Orchestration of Agents with Diverse Roles and Expertise"
source: "Proposers' Day slides, slide 6"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, state-of-the-art]
---

# State of the Art: Orchestration of Agents with Diverse Roles and Expertise

## Industry focus

- **Foundation Model (FM\*):** FMs include Large Language Models (LLMs), Visual Language Models (VLMs), and Visual Language Action Models (VLAs).
- **Single Agent System (SAS):** examples shown on the slide:

| Devin — "the AI software engineer" | Harvey — "Unprecedented legal AI" |
|---|---|
| ![Devin product card](assets/images/foundation-model-devin.png) | ![Harvey product card](assets/images/foundation-model-harvey.png) |

- **Centrally Orchestrated Multi-agent Systems (MAS):** the slide leads into **MAS Architectures with Diverse Roles and Expertise**.

### MAS architectures with diverse roles and expertise

![MAS architectures panel: AgentVerse workflow and benchmark table, aggregation by voting, and a debate/Reddit-style forum](assets/images/state-of-the-art-mas-architectures.png)

*Original slide panel. It shows three orchestration patterns: an AgentVerse workflow benchmarked against SAS; multiple SAS agents feeding an aggregation step (e.g. voting); and multiple SAS agents interacting through a debate/Reddit-style forum.*

**AgentVerse benchmark table shown on slide:**

| Task | Qwen2.5 SAS | GPT-4o SAS | Qwen2.5 MAS |
|---|---:|---:|---:|
| MBPP-S | 80.2 | 85.4 | 90.5 |
| Math500 | 84.4 | 81.3 | 95.8 |

**Slide citations / sources:** AgentVerse claim — Jin et al., arXiv (2025); Chen et al., ICLR (2024). Debate/Reddit-style forum panel — Source: moltbook; Source: arXiv:2506.16010. AgentVerse workflow rounds show roles such as Architect/Designer/Engineer progressing to a "New State" across Rounds 1–3.

> **DoW missions that do not have fixed workflows will need decentralized, self-organized, multi-agent systems.**

> **Q&A clarifications:** AI agents are provided by the TA3 T&E performer, not built by TA1/TA2 teams (`Q79`); the program expects heterogeneous agents with a mix of modalities including LLMs/VLMs/VLAs (`Q47`, `Q75`, `Q107`); no constraints on model parameter count (`Q43`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "The goal of DICE is to develop a team of AI agents, not to improve the single AI brain where the focus of the commercial world currently is. We do expect commercial world to create better foundation models, then be able to wrap these foundation models with roles, memory, and tools to create better agents. And then ... there is a growing recognition that complex tasks require multiple agents with different roles and expertise. A single agent is unable to accomplish that." — `[06:25–07:00]`

> "One example that I have here is AgentVerse ... this was one of the first papers which showed that you can take a multi-agent system with really few number of agents using much smaller model to be able to outperform frontier models with trillions of parameters. That used benchmarks from mathematical reasoning and coding. But ... the main message that you can have multi-agentic systems beat larger single agents has been replicated across multiple different applications." — `[07:00–07:33]`

> "Now the simplest architecture for a multi-agent system is to have single agents solve different tasks and then have an aggregation and the simplest aggregation could be ... multiple agents interact with each other through debate or through a Reddit style forum. ... But this centralized orchestration would work well for commercial needs where you have a workflow available. You know what roles different agents have to play and how they should interact with each other. But DoW missions which will operate in completely novel environments which could change dynamically when workflows are not available. What we need is a decentralized self-organization of AI agents that can adapt to the mission and change in environment." — `[07:38–08:34]`

**What the transcript adds:**

- **Commercial baseline:** better foundation models → wrapped with **roles, memory, and tools** into agents → multi-agent systems for complex tasks.
- **Evidence point:** AgentVerse showed smaller models in a multi-agent system outperforming larger single/frontier models on math reasoning and coding benchmarks; the message has replicated across applications.
- **Basic architecture patterns:** independent agents solving tasks followed by **aggregation (e.g., voting)**, or agents interacting through **debate / Reddit-style forum**.
- **Why centralized orchestration breaks for DoW:** it works when a workflow is known and roles/interactions are predefined; DoW missions occur in novel, dynamically changing environments where workflows are unavailable.
- **Live instance noted:** the speaker points to a recent Reddit-style multi-agent forum incident (ASR: "bold book fiasco") as an instance of this debate/Reddit-style integration pattern.
- **Implication named by speaker:** need decentralized self-organization that adapts to the mission and environment.

Full raw excerpt: [Section 04 transcript](assets/transcripts/transcript.md) (source lines 47–62, `06:25–08:34`).

## Engineering extraction

### Baseline being built upon

- The commercial frontier spans **Foundation Models → Single Agent Systems → Centrally Orchestrated Multi-Agent Systems**.
- Foundation models include **LLMs, VLMs, and VLAs**; agents wrap foundation models with **roles, memory, and tools**.
- Diverse-role multi-agent systems can outperform single agents; the slide uses **AgentVerse** (Qwen2.5 32B MAS vs. GPT-4 SAS) as an example.
- Orchestration patterns shown:
  - agents solve tasks independently → **aggregation/voting**
  - agents interact via **debate / forum**
  - **centrally orchestrated MAS** with explicit roles and workflows

### Gap DICE targets

- Centralized orchestration presumes **available workflows**, known roles, and pre-programmed interactions.
- DoW missions occur in **novel environments** that can change dynamically when workflows are unavailable.
- Therefore the target is **decentralized self-organization** that adapts to the mission and changes in the environment — not a static workflow orchestrator.

### Requirements and constraints

- Support **diverse roles and expertise** across multiple agents.
- Support **heterogeneous models/modalities** (LLM, VLM, VLA).
- Do not require fixed, pre-known workflows for mission execution.
- Enable adaptation when the mission or environment changes.
- Build on expected commercial advances in foundation models and agents rather than trying to replace them.

### Open questions for a future engineering spec

- What constitutes a "workflow" that the system must operate without, and how is its absence tested?
- What role/expertise/capability description is needed so agents can be composed?
- How should DICE evaluate whether decentralized self-organization beats aggregation, debate/forum, and centralized orchestration on complex tasks?
- Which agent modalities and production agent interfaces must be supported?
- What tasks require multiple agents versus a single agent, and how is that boundary determined?
- What failure or degradation modes of debate/forum-style multi-agent interaction must be avoided?

### Implications for the future spec

- Treat **heterogeneous roles/expertise and model modalities** as explicit inputs, not an afterthought.
- Design and evaluate against missions **without fixed workflows**; workflow-based orchestration is a comparison baseline, not the target.
- Include the demonstrated multi-agent benefit (smaller models cooperating can outperform larger single agents) as motivation, but validate it under DICE's dynamic and contested conditions.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 6 — *State of the art: Orchestration of Agents with Diverse Roles and Expertise* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 47–62, `06:25–08:34` |
| Images | [state-of-the-art-mas-architectures.png](assets/images/state-of-the-art-mas-architectures.png), [foundation-model-devin.png](assets/images/foundation-model-devin.png), [foundation-model-harvey.png](assets/images/foundation-model-harvey.png) |
