---
title: "TA1-TA2 Interdependence: Coordination Needs and Enables Control"
slide: 14
section: "12 TA1-TA2 Interdependence - Coordination Needs and Enables Control"
source: "Proposers' Day slides, slide 14"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, interdependence, ta1, ta2]
---

# TA1-TA2 Interdependence: Coordination Needs and Enables Control

![Slide visuals: a loop linking coordination horizon, coherence/alignment, control targets, and joint local-adaptor development, alongside a dog-sled team photo](assets/images/ta1-ta2-interdependence-visuals.png)

*Original slide visuals. The loop labels are: **Set Coordination and Planning Horizon**; **Ensure Coherence, Alignment**; **Jointly Develop Local Adaptor**; **Define Control Targets**. The dog-sled team illustrates coordinated control of a group. Dog-sled image credit on slide: commons.wikimedia.org/wiki/File:DogSledRace.jpg.*

## Slide text

- Scalable coordination of large agent populations over long time horizons requires controllable agents that do not lose role coherence across multiple interaction steps.
- In turn, the controller must enforce constraints needed for coordination while preserving agents' capacity for novel course-of-action discovery.
- This deep coupling makes integrated coordination-control solutions critical.

> **Q&A clarifications:** TA1+TA2 must be proposed as a single integrated effort with partial awards highly unlikely (`Q30`, `Q61`), though teaming can split infrastructure/coordination and control contributions (`Q64`); the local adapter should be vendor-agnostic by design (`Q65`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "One thing I will mention is that TA1 and TA2 coordination and control are very intertwined. I will use the analogy of the typical intelligent agents that we have learned how to control for centuries — horses, dogs ... and what has been observed is that it's sometimes easier to coordinate and control them together in groups than to do it individually. The same I believe applies to AI agents." — `[29:39–30:18]`

> "Even for the problem of control, trying to take a single AI agent and ... controlling it on its own through some sort of manual monitoring ... based on static rules is going to be challenging. We will require a whole network of other AI agents which are capable to be able to actually monitor and control another AI agent. So coordination has a role to play in control, and obviously if you have an uncontrolled agent trying to coordinate that is going to be very difficult. If you have agents which ... completely lose their coherence after a few iterations of interaction you can't build a coordinated multi-agentic system that can execute complex missions over a longer horizon of time. So coordination [and] control [are] going to be really intertwined together." — `[30:18–31:06]`

> "We expect that coordination will set expectations, invariance properties, to the controller, and [the] controller will come back and say, well, this is the assumed guarantee contract I can possibly give you on what I can achieve, and based on that go and figure out what's the right way to do coordination. Because of that we are going to have TA1 and TA2 be proposed as joint proposals. We will not have TA1-only proposals and TA2-only proposals. ... Given how these two are really intertwined together, we are going to have joint TA1-TA2 proposals." — `[31:06–31:46]`

**What the transcript adds:**

- The speaker uses **groups of trained animals** as an analogy: it can be easier to coordinate/control agents as a group than individually.
- Controlling a single powerful AI agent via manual/static-rule monitoring is expected to be difficult; a **network of other AI agents** may be needed to monitor/control an agent.
- Control without coordination is impractical: incoherent agents cannot sustain coordinated long-horizon missions.
- A concrete exchange relationship is described:
  - coordination sets **expectations and invariance properties** for the controller
  - controller returns a **guarantee contract** describing what it can achieve
  - coordination is then designed around that guarantee
- Because of this coupling, **TA1 and TA2 must be proposed jointly**; TA1-only and TA2-only proposals are excluded.
- The speaker notes that **TA2 has a large existing control literature** and will likely attract many interested proposers, while **TA1 is a newer and more challenging problem** — reinforcing the decision to require joint proposals.

Full raw excerpt: [Section 12 transcript](assets/transcripts/transcript.md) (source lines 222–238, `29:39–31:46`).

## Engineering extraction

### Coupling requirements

- **Coordination needs coherent agents:** long-horizon coordination over large populations requires agents that maintain role coherence across multiple interaction steps.
- **Control must serve coordination:** the controller must enforce constraints required for coordination.
- **Control must preserve agility:** constraints cannot eliminate novel course-of-action discovery.
- **Control benefits from coordination:** other AI agents may form a monitoring/control network; coordination has a role in controlling agents.
- **Integrated solutions required:** coordination and control are deeply coupled; TA1 and TA2 must be developed together.

### Coordination–control contract

The slide diagram shows a four-node loop:

1. **Set Coordination and Planning Horizon** (slide label)
2. **Ensure Coherence, Alignment** (slide label)
3. **Define Control Targets** (slide label)
4. **Jointly Develop Local Adaptor** (slide label)

The transcript elaborates the feedback between nodes: coordination sets expectations/invariance properties for the controller; the controller returns a **guarantee contract** for what it can achieve; coordination is then designed around that guarantee.

### Open questions for a future engineering spec

- What form do the **invariance properties / expectations** supplied by coordination take?
- What is the representation and semantics of the **guarantee contract** returned by the controller?
- How are control targets derived from the coordination horizon and mission?
- What monitoring/control roles can peer agents play, and under what trust assumptions?
- How can the local adaptor be jointly designed for both coordination and control concerns?
- How is the trade-off between constraint enforcement and creative course-of-action discovery measured?
- How does failure or compromise in one agent affect the coupled coordination-control loop?

### Implications for the future spec

- Treat **TA1 coordination and TA2 control as one integrated system contract**, not independently optimizable modules.
- Specify the **coordination ↔ controller interface** (expectations/invariance properties ↔ guarantee contract).
- Require evaluation of both **coherence/constraint satisfaction** and **novelty/agility** in long-horizon multi-agent interactions.
- Consider peer-agent monitoring/control as part of the resilience/coupling design space.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 14 — *TA1-TA2 Interdependence: coordination needs and enables control* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 222–238, `29:39–31:46` |
| Images | [ta1-ta2-interdependence-visuals.png](assets/images/ta1-ta2-interdependence-visuals.png) |
