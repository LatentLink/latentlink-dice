---
title: "Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives"
slide: 5
section: "03 Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives"
source: "Proposers' Day slides, slide 5"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, properties, failure-modes]
---

# Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives

## Slide model

**Flow shown on the slide:**

`Single Agent System` + `Local Adaptor` → **Decentralized self-organization** → **Controlled emergence of scalable, adaptable and resilient AI collective**

**Single-agent terms:**

- **E = Environment:** Only partially synchronized world models
- **A = Action:** Local decision-making
- **O = Observation:** Partial observability
- **Shared Plan and Context to other Agents** — document symbol

**Mission actor:** the network diagram includes a **Mission** person icon at top centre (the human mission-giver).

**Failure and disruption conditions depicted in the agent network:**

- Compromised
- Failure
- Conflicting Information
- Broken Link
- Rogue
- `……` (the slide indicates further conditions)

![Slide 5 diagram: local adaptor, single-agent system, heterogeneous agent network, failure conditions, and the decentralized self-organization to controlled emergence flow](assets/images/future-conflicts-diagram.png)

*Original slide 5 diagram, cropped from the Proposers' Day PDF (diagram only; title and slide bullets excluded).*

**Decentralized self-organization is key to a multiagent AI collective that is:**

- **Scalable:** Executes long time horizon complex missions by sharing mission goals and intent across several role-specialized agents.
- **Adaptable:** Enables rapid, decentralized decisions and reconfiguration of roles in high-tempo environments.
- **Resilient:** Tolerates uncertainty and survives agent drop-offs under contested and degraded conditions.
- **Plug-and-play:** Easily integrates heterogeneous, multi-vendor SOTA AI agents.

> **Q&A clarifications:**
> - **Sparse communication:** agents do not communicate with everyone; partial observability and no awareness of full collective state are explicit assumptions (`Q72`, `Q73`).
> - **Resilience levels:** policy-level, substrate-level, and instrumentation-level resilience are all in scope (`Q13`).
> - **Adversarial focus:** attacks target local models and the information they receive, not underlying network infrastructure (`Q53`); comms-limited/denied environments are in scope (`Q97`).
>
> See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

The speaker positions DICE as building a better **AI team**, not a better single brain, then walks through the operational conditions behind the four properties.

> "The goal of DICE is not to improve on that. Rather, what we're looking for is a way to be able to build a better AI team." — `[02:01]`

> "Most of the effort in the commercial world is about trying to develop more and more powerful foundation models. ... [agent AI systems] ... have now presented a completely new form of cognitive agility that is going to fundamentally reshape our socio-economic and military infrastructure. We are attempting to ... build the next level of cognition." — `[02:18–02:51]`

> "Now ... the needs of commercial world and DoD are not exactly aligned. For DoD we require really very scalable network of agents ... for now the proxy of it could be just the number of agents." — `[03:30–03:47]`

> "Future conflicts where they're going to be AI agents, they're going to unfold at machine speed. And intelligence of a match in these conflicts will require the capability of AI agents being able to self assemble, self-organize themselves into effective teams that can adapt quickly to a change in environment and are resilient to adversarial attacks. That's what DICE is attempting to build." — `[03:00–03:26]`

> "We require a large number of agents with very different roles working together for longer time horizon without losing coherence and we expect the network to have agents which will only have partial observability. We cannot assume that each agent will know exactly what the world is. And the communication bandwidth limitations will make it very difficult for the agents to be able to come up with a single shared world model across all agents. That necessitates a decentralized approach where each agent can locally make their decisions based on the observation and the world model that they have. We will have no shared truth across the entire network." — `[03:30–04:28]`

> "AI agents could be taken down. The network could suffer connection breakdowns. There could be agents which get adversarily compromised. There could be agents which just go rogue. ... the information that would be present in the network even that could be contradictory for benign purposes because different agents just have different observation or they could be maliciously contradictory as well. We require the network to be robust to all these kinds of failure." — `[04:43–05:16]`

> "We require some level of plug-and play here. We need methods which are able to quickly transfer over to different architectures, different vendors and for that TIC [DICE] will attempt to create an adapter that can interface locally with a single agent be able to control the agent itself and also mediate the conversation between different agents. This local adapter through peer-to-peer coordination and local inference control should help us create a scalable, adaptive, and resilient network of AI agents." — `[05:32–06:13]`

**What the transcript adds:**

- **Why teams:** the commercial focus is better foundation models and agents; DICE's target is better **AI teams**.
- **Different needs:** commercial and DoD needs are "not exactly aligned"; DoD needs a very scalable agent network, with number of agents as the initial proxy for scale; commercial-model advances bring cognitive agility that is expected to reshape socio-economic and military infrastructure.
- **Tempo and threat context:** future conflicts unfold at machine speed and require rapid self-assembly, adaptation to environmental change, and resilience to adversarial attack.
- **Partial observability is fundamental:** no agent has the full world picture; bandwidth limits prevent a single shared world model; there is **no shared truth** across the network.
- **Local decisions:** each agent decides locally from its own observations and local world model.
- **Failure taxonomy:** agents taken down, connection breakdowns, adversarial compromise, rogue agents with misaligned instrumental goals, and benign or malicious conflicting information.
- **Plug-and-play rationale:** commercial agents will continue improving during the program; the approach must transfer across architectures and vendors.
- **Adapter role:** a local adapter interfaces with one agent, controls that agent, and mediates conversations between agents; peer-to-peer coordination plus local inference control is the proposed route to the four properties.

Full raw excerpt: [Section 03 transcript](assets/transcripts/transcript.md) (source lines 15–46, `01:48–06:13`).

## Engineering extraction

### Collective properties to design for

| Property          | What the slide and speaker require                                                                                                                                                      |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scalable**      | Long-time-horizon complex missions; share mission goals and intent across many role-specialized agents; maintain coherence across many agents with different roles.                     |
| **Adaptable**     | Rapid decentralized decisions and role reconfiguration in high-tempo environments; adapt quickly to environmental change; not limited to workflow-based coordination.                   |
| **Resilient**     | Tolerate uncertainty; survive agent drop-offs under contested and degraded conditions; remain robust to failures, compromises, rogue agents, broken links, and conflicting information. |
| **Plug-and-play** | Integrate heterogeneous, multi-vendor SOTA agents; transfer across architectures and vendors; support an adapter boundary between the agent and the collective.                         |

### System model constraints

- **Partial observability:** agents do not have the full world state; only partially synchronized world models are assumed.
- **Communication limits:** bandwidth constraints prevent a single shared world model across all agents.
- **No shared truth:** the collective must operate without assuming one global truth.
- **Local action and observation:** each agent makes local decisions from its own observation (`O`), environment (`E`), and action (`A`).
- **Shared plan/context:** agents exchange **shared plan and context** with other agents (slide document symbol), but this must coexist with partial observability and no single shared world model.

### Failure and threat assumptions to cover

- **Failure** conditions (failed agents)
- **Compromised** agents
- **Rogue** agents with goals misaligned with the mission
- **Conflicting Information** — both **benign** (different observations) and **malicious**
- **Broken Link** / connection breakdowns
- **Agent drop-offs** and agents taken down
- **Adversarial attacks** in contested environments

### Open questions for a future engineering spec

- How much partial observability and communication sparsity must the system tolerate?
- What communication assumptions and bandwidth limits define a contested/degraded network?
- What makes a shared plan/context useful if there is no shared world model or shared truth?
- What is the scope of the **local adapter**: which agent interfaces, controls, and inter-agent conversations must it mediate?
- What constitutes **plug-and-play** in practice for different model architectures and vendors?
- How should agents detect or contain compromised/rogue peers and conflicting information without a named trust mechanism?
- What are the quantitative boundaries for "many agents", "long time horizon", and "high-tempo"?

### Implications for the future spec

- Define the **system boundary** clearly: each agent has a local adaptor with peer-to-peer coordination and local inference control; the collective has no guaranteed shared world model.
- Treat **scalability, adaptability, resilience, and plug-and-play** as explicit design and evaluation dimensions, each with its own failure cases.
- Specify the **failure and adversary model** up front, including both benign and malicious conflicting information.
- Specify how local autonomy and shared plan/context interact without assuming global observability or truth.
- Treat adaptation to continuous commercial agent improvements as a **portability/compatibility requirement**, not an afterthought.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 5 — *Future conflicts unfolding at machine speed will need autonomous AI collectives* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 15–46, `01:48–06:13` |
| Images | [future-conflicts-diagram.png](assets/images/future-conflicts-diagram.png) (composite diagram) plus individual extracted glyphs in `assets/images/` |
