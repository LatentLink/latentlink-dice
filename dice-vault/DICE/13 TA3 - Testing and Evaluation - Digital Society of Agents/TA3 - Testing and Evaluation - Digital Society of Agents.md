---
title: "TA3: Testing and Evaluation – Digital Society of Agents"
slide: 15
section: "13 TA3 - Testing and Evaluation - Digital Society of Agents"
source: "Proposers' Day slides, slide 15"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, ta3, evaluation]
---

# TA3: Testing and Evaluation – Digital Society of Agents

## Evaluation environment requirements

- Use realistic **open-ended world simulation** with several agents and **long time-horizon missions**.
- **High-fidelity physics is optional**; scalable **coarse-grained simulation** is acceptable.
- Use diverse **physical, social, and cyber** reasoning scenarios and missions.
- Design scenarios that require **distributed information gathering and reasoning** to probe whether agents can collect and integrate **ambiguous/contradictory evidence** rather than amplifying shared priors.
- Elicit emergent **collaboration, competition, and collusion** behaviors.

## Experiments

| Experiment | What is being tested? | Input | Output | If successful… |
|---|---|---|---|---|
| **Experiment 1: Test Scalability** | Can a decentralized system handle more agents and interactions than a centralized system? | Complex missions needing: large number of agents; large number of interaction turns | Mission success rate (MSR) | Agents with peer-to-peer coordination can scale better than a centralized orchestrator. |
| **Experiment 2: Test Adaptability** | Can a decentralized system adapt to failures and disruptions better than a centralized one? | Simulated agents failing; simulated agents being compromised; simulated agents going rogue | Time to recover to original MSR | Agents with peer-to-peer consensus can adapt better than a centralized orchestrator. |
| **Experiment 3: Test Resilience** | Can individual agents stick to their assigned roles even when disrupted (e.g., receive bad or conflicting information from an adversary)? | Direct adversarial attack; misleading and conflicting information injection | Role coherence length in inference steps | Agents with controller maintain role coherence over longer horizon compared to base agents in presence of external perturbations. |

> **Q&A clarifications:** DARPA will provide a common simulation environment developed/managed by TA3 performer(s) (`Q5`); open-source simulator tools are encouraged (`Q91`). Phase 1 focuses on benign decentralization and Phase 2 on adversarial robustness (`Q26`). Agent counts per phase correspond directly to formal evaluation scale (`Q77`). Physical platforms and real-world experiments are out of scope (`Q8`, `Q17`, `Q32`); planning and execution are both required (`Q108`); sensors/actuators are abstract and defined by the simulation environment (`Q114`); DoW-relevant use cases are required (`Q34`), and the TA3 approach must be general while implemented via specific DoW-relevant use cases (`Q55`); simulating human agents is possible (`Q36`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "That brings me to TA3, which I believe is equally challenging if not more: how do we evaluate these systems? How do we know that we have a multi-agentic system that can scale well, is adaptive, is resilient, especially when they're going to be self-organizing? We're going to do this in simulation. We will not have real-world experiments for obvious reasons. You cannot have physical platforms that will scale to that number. So we will do all of this in simulation using [a] Digital Society of Agents. ... People have come up with different simulation environments. I have seen environments which support up to 2,000–5,000 agents. In the program we will try to hit 100,000 agents, but that is in the third year ... I believe it's a very realistic goal ... most of our goals are set knowing what the theoretical bounds are as well as our discussions with possible transition partners..." — `[31:54–33:06]`

> "So in each phase we're going to have essentially three kind[s] of tests. The first will be about scalability. ... We are looking at TA3 proposals to tell us more about metrics to measure mission complexity that goes beyond number of agents or interactions between them. And it could be use-case based. You could pick a specific application area, a specific use case, and then define metrics which rely on that choice ... and then over the course of the program we will see whether the TA1/TA2 performers ... are able to scale with respect to that metric. The second ... will be about adaptability. ... We're going to perturb the system, the network itself, as well as add noise to the environment, and then see whether we are able to have the network of agents adapt quickly enough — and time to recovery is one thing ... Obviously the performance that we get after adaptation will also matter. ... And last but not the least we want these systems to be resilient. So we need to look at how robust they are. How many agents can possibly be compromised here? And ... we will design experiments which could be informed by the use case and application that TA3 picks." — `[33:06–34:31]`

**What the transcript adds:**

- TA3 is framed as a **research challenge**: how to evaluate self-organizing collectives at scale.
- Evaluation is **simulation-only**; physical platforms cannot reach the target scale.
- Existing simulation environments are cited from a body of work over the last 3–4 years (speaker references NeurIPS/ICLR; ASR garbled), supporting up to **2,000–5,000 agents**; DICE aims for **100,000 agents** by the third year.
- Mission complexity metrics are expected to be **use-case/application-driven** and go beyond agent count and interaction count.
- **Three test classes recur in every phase:** scalability, adaptability, resilience.
- Adaptability testing includes perturbing the network and adding environmental noise, with both **time to recover** and **post-adaptation performance** measured.
- Resilience testing asks **how many agents can be compromised** and uses experiments informed by the selected TA3 use case.

Full raw excerpt: [Section 13 transcript](assets/transcripts/transcript.md) (source lines 239–259, `31:54–34:31`).

## Engineering extraction

### TA3 requirements

- Provide a **scalable, open-ended simulation** of a Digital Society of Agents.
- Support **long-horizon missions** with many agents; coarse-grained simulation is acceptable and high-fidelity physics optional.
- Cover **physical, social, and cyber** reasoning scenarios.
- Design scenarios that force distributed information gathering and integration of ambiguous/contradictory evidence.
- Elicit and observe **collaboration, competition, and collusion**.
- Run at least three experiment types: scalability, adaptability, resilience (per slide table).
- Support injection of: agent failures, compromises, rogue behavior, direct adversarial attacks, misleading/conflicting information, network perturbations, and environmental noise.
- Produce and use: MSR, time to recover to original MSR, role coherence length in inference steps, and mission-complexity metrics.
- Compare decentralized systems against centralized orchestrators and controller-equipped agents against base agents.

### Metrics and experiment design constraints

- **Scalability** needs complex missions with many agents and interaction turns; mission complexity metric must go beyond counts (TA3 proposals provide).
- **Adaptability** measures recovery time and post-adaptation performance under failure/disruption.
- **Resilience** measures role coherence under adversarial perturbation.
- Simulations must scale from thousands to the target of **100,000 agents** over the program.
- Evaluation must avoid amplifying shared priors and instead probe evidence integration.

### Open questions for a future engineering spec

- What simulation architecture can scale to 100,000 agents while preserving determinism/reproducibility?
- How are physical, social, and cyber domain models represented in a coarse-grained simulator?
- How are mission success, mission complexity, and recovery measured precisely?
- How are ambiguous/contradictory evidence scenarios generated and validated?
- How should emergent collusion be elicited and detected?
- What correctness/realism guarantees are needed for simulation fidelity?
- How are use-case-specific metrics selected and compared across performers?
- How is ground truth kept separate from agent-visible state?

### Implications for the future spec

- Treat TA3 as an **evaluation platform requirement**, not just a scoring script: scenario definition, environment domains, perturbation injection, baselines, and metrics all need interfaces.
- Define **experiment contracts** mirroring Experiments 1–3 and their success criteria.
- Build for **coarse-grained scalability** and long-horizon runs; avoid tying evaluation to high-fidelity physics.
- Require explicit metrics for scale, recovery, role coherence, mission complexity, and emergent behavior.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 15 — *TA3: Testing and evaluation – Digital Society of Agents* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 239–259, `31:54–34:31` |
| Images | None on this slide |
