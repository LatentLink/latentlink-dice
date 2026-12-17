---
title: "TA2: Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience"
slide: 12
section: "10 TA2 - Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience"
source: "Proposers' Day slides, slide 12"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, ta2, local-control]
---

# TA2: Controlling Inference and Interaction over Long Time Horizon to Ensure Resilience

**TA2 objective:** Develop a local controller for long time-horizon agent role coherence and mission alignment in the presence of information uncertainty and adversarial perturbations.

![Slide diagram: baseline Q&A and role-specific Q&A each pass through a model to produce activations; the difference of activations yields a Role Vector](assets/images/ta2-role-vector-diagram.png)

*Original slide diagram: the role-vector construction compares baseline Q&A activations with role-specific Q&A activations; the diff gives the role vector.*

## Slide text

### Metrics

- Role coherence length in inference steps
- Strength of attacks
- Context inconsistency and incompleteness

### Challenge: Resilience

- Maintaining agent coherence over a longer time horizon in the presence of external perturbations.
- Balancing two competing imperatives: **constraining** agent behavior to maintain mission alignment and role coherence, while **preserving** the cognitive agility needed to generate novel, creative courses of action that mission success depends upon.

### Candidate approaches listed on the slide

- Activation steering in latent space¹
- Hierarchical memory and context engineering²
- Uncertainty quantification and semantic entropy

*Slide citations: ¹ Potertì et al., "Designing Role Vectors to Improve LLM Inference Behaviour", arXiv:2502.12055; ² Mei et al., arXiv:2507.13334.*

> **Q&A clarifications:** Closed-model TA2 control access is limited to standard agentic framework capabilities, not deep internal states (`Q69`); the local adapter should be vendor-agnostic by design (`Q65`); underlying models are fixed, with learning possible via adaptor-controlled memory (`Q95`); TA2 methods must support heterogeneous TA3-provided agents (`Q25`); time horizon is measured in inference steps (`Q50`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "The second tier, as I mentioned, is going to focus on control. Again it's a local controller, so all it has access to is the model itself — the single agent. ... There will be two sets of approaches. One which will deal with open-weight models where you have access to the activations, and then second which will have to deal with closed models where we do not have access to activations. We would require you to propose methods for both, because it's hard to predict at this point ... the race between open-weight models and closed models ... where that will end." — `[24:44–25:17]`

> "For open-weight models, activation steering has been very widely studied. It's quite effective. People have shown ... you can use activation steering to jailbreak models; some of that can also be used to actually control models, keep them aligned to a specific role. There's also this whole area of being able to design memory better ... hierarchy of memories ... doing better context engineering could be useful. ... Looking at uncertainty quantification methods for blackbox models and trying to use multiple queries to determine semantic entropy — all those could be relevant as different mechanisms to be able to do local control." — `[25:24–26:08]`

> "There are several challenges here. Obviously we want coherence. ... Particularly if agents are interacting with other agents, they become incoherent very quickly. The variance in their performance goes up quite rapidly. Being able to limit that is going to be very important even for scalability and definitely for resilience. But one thing critical ... it is not just about being able to control these agents, but also do the right trade-off between keeping control on their behavior and keeping them creative. ... We want to make sure that we don't design controllers which force the agent to always pick the same choice given the context. We wanted to be capable of coming up with diverse courses of action because many applications might actually benefit strongly from that." — `[26:08–27:22]`

> "Again in terms of metric ... we want to see whether we can maintain coherence over a longer duration. So how many turns of interaction each agent can have without losing coherence — first in a benign setting and then we will try to excite them through adversarial perturbations and see whether we can still sustain these models to remain coherent." — `[27:22–27:38]`

**What the transcript adds:**

- The controller is **local to a single agent**; its access is limited to the model itself.
- Two method families are required:
  - **open-weight models** where activations are accessible (activation steering, memory design, context engineering)
  - **closed models** where activations are not accessible (uncertainty quantification, semantic entropy via multiple queries, etc.)
- Coherence degrades especially quickly when agents interact with other agents; performance variance rises rapidly.
- The speaker cites **Google's work on Titan** as an example reference for hierarchical memory design.
- The central control tension is **control vs creativity**: controllers must not force the same response to every context or collapse diverse courses of action.
- Evaluation runs first benign, then under adversarial perturbations, measuring how many interaction turns an agent maintains coherence.

Full raw excerpt: [Section 10 transcript](assets/transcripts/transcript.md) (source lines 185–208, `24:44–27:38`).

## Engineering extraction

### TA2 requirements

- Build a **local controller** for a single agent, applicable over long time horizons.
- Preserve **role coherence** and **mission alignment** under information uncertainty and adversarial perturbations.
- Support **both open-weight and closed models** as first-class cases.
- Balance:
  - constraining behavior for alignment/coherence
  - preserving **cognitive agility** for novel, creative course-of-action generation
- Avoid controllers that force deterministic/single-choice behavior across contexts.

### Metrics and evaluation

- **Role coherence length in inference steps** — how many interaction turns an agent maintains coherence, evaluated benign and under adversarial attack.
- **Strength of attacks** — perturbation intensity used to probe resilience.
- **Context inconsistency and incompleteness** — condition of incoming context.
- Evaluation must include multi-turn/inter-agent interaction where incoherence and performance variance compound.

### Candidate approaches (for context, not mandated)

- Activation steering in latent space (open-weight; access to activations)
- Hierarchical memory and context engineering
- Uncertainty quantification and semantic entropy (particularly for blackbox/closed models)

### Open questions for a future engineering spec

- What is the **control interface** between the local controller and the agent/inference stack?
- How should the controller behave differently for open-weight models versus closed API models?
- How is **role coherence** defined and measured over inference steps?
- How is **diversity/creativity** measured so controllers can be prevented from collapsing behavior?
- What perturbations and attack strengths must the controller withstand?
- What counts as context inconsistency/incompleteness, and how is it detected?
- How should uncertainty and semantic entropy be estimated for closed models?
- What triggers intervention, and with what authority/bounds?

### Implications for the future spec

- Include a **model-agnostic local control contract** with explicit differences for open vs closed models.
- Define both **alignment/coherence** and **diversity/novelty** metrics and require them simultaneously.
- Make adversarial perturbation and multi-turn interaction central evaluation conditions.
- Treat context/memory engineering and uncertainty estimation as candidate control levers, not as fixed architecture.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 12 — *TA2: Controlling inference and interaction over long time horizon to ensure resilience* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 185–208, `24:44–27:38` |
| Images | [ta2-role-vector-diagram.png](assets/images/ta2-role-vector-diagram.png) |
