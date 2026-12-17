---
title: "Basis of Confidence: Activation Steering Reinforcing Role Improves Performance"
slide: 13
section: "11 TA2 Basis of Confidence - Activation Steering Reinforcing Role Improves Performance"
source: "Proposers' Day slides, slide 13"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, ta2, evidence]
---

# Basis of Confidence: Activation Steering Reinforcing Role Improves Performance

## Two lines of evidence

### Platonic representation hypothesis

**Claim:** As AI models improve, their internal representations become more aligned.

![Convergence to general competence chart: intra-bucket alignment rises as the percentage of VTAB tasks solved increases](assets/images/platonic-representation-convergence-chart.png)

*Source: Huh et al., 2024 (ICML). Shared representation across models enables common **control strategy** across agents.*

### Activation steering reinforcing role

**Claim:** An agent's performance can be improved by steering its internal representations to reinforce a specific role.

![Bar chart of performance change (%) for negation of roles, reinforce role and 3x reinforce role across four job roles](assets/images/activation-steering-role-chart.png)

- **Negation of roles:** actively telling the model not to be a certain role
- **Reinforce role** with magnification when needed
- **Subspace identification** for effective activation control

**Job roles shown in the chart:** Electronics Technician, Data Scientist, Software Engineer, Web Developer.

*Slide sources: Potertì et al., "Designing Role Vectors to Improve LLM Inference Behaviour", 2025 (arXiv:2502.12055); Pramanik et al., ICLR 2026.*

> **Slide caveat:** Methods assume simple, single-request prompts rather than multiturn tasks requiring continuous control.

> **Q&A clarifications:** Complementary representations (`Q92`), self-assessment of other agents' representations/uncertainties (unnumbered Q after `Q93`), and learning about other agents/imitation (`Q94`) are in scope; underlying agent models are fixed while agents can learn via adaptor-controlled memory (`Q95`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "Two papers that I will point out here which give us basis of confidence about why this problem is tractable. The first one is ... a whole series of papers that has come on this topic. It goes by the name of platonic representation hypothesis. What is interesting is that it has been observed that across different models once they become high performant the representation space becomes somewhat similar to each other. ... This almost appeals to the theory of mind kind of approach to controlling agents which have models for which we do not have weights available. We could use proxies knowing very well that if I have a proxy which performs very similarly or has high performance then any kind of feedback that I can get from this proxy would likely be similar for the closed models as well." — `[27:46–28:57]`

> "The second has to do with activation steering. People have shown that you can find a role vector corresponding to what kind of activations you observe when the system prompt of an agent has directed an agent to have a specific role and then be able to keep driving the agent to stick to that specific role vector in the activation space. If you do that the performance of the agents becomes better and in fact if you apply control in the reverse direction the agents' performance goes down, which indicates that there is a strong correlation between what we are thinking as role vector and what really controls the role-like behavior of these agents." — `[28:57–29:28]`

**What the transcript adds:**

- The Platonic representation hypothesis is proposed as a route to **proxy-based control of closed models**: use a high-performing proxy model's representation/feedback under the expectation that aligned representations behave similarly.
- Role vectors are derived from activations observed when a system prompt directs the agent into a role.
- Evidence includes both positive steering (reinforce role improves performance) and reverse control (degrades performance), suggesting a causal link between role vector directions and role behavior.
- The slide explicitly limits current methods to simple single-request prompts, not multi-turn continuous control.
- The transcript's verbal description of the Platonic chart axes (`[28:13–28:22]`) is garbled/self-contradictory; the caption above follows the slide's chart labels.

Full raw excerpt: [Section 11 transcript](assets/transcripts/transcript.md) (source lines 209–221, `27:46–29:28`).

## Engineering extraction

### Evidence signals

- **Cross-model alignment:** representation similarity increases as models become more capable, motivating shared/portable control strategies across heterogeneous agents.
- **Proxy control:** because closed models expose no weights/activations, behavior of a strong proxy model may inform control of closed models.
- **Role vectors:** role-specific activations can be extracted and used to steer behavior; reinforcement improves performance, negation degrades it.
- **Control actions named:** role negation, role reinforcement/magnification, subspace identification.

### Limitations and cautions

- Current methods assume **single-request prompts**, not continuous multi-turn control over long horizons.
- Evidence is experimental/academic; transfer across architectures/vendors and to closed blackbox models is a hypothesis requiring validation.
- The slide does not establish stability of role steering under interaction, attacks, or mission evolution.

### Open questions for a future engineering spec

- How can role/representation control work continuously across **multi-turn interactions** and long-time horizons?
- How should closed-model control use proxies without assuming weight access?
- How is representation similarity measured, and does it predict control transfer?
- How stable are role vectors across models, tasks, and interactions?
- What happens when multiple roles or conflicting role constraints apply?
- How is the effect of steering validated for mission alignment versus mere role mimicry?
- What intervention authority and safeguards apply to latent-space control?

### Implications for the future spec

- Include a **cross-model control strategy** requirement, covering both open-weight latent access and closed-model proxies.
- Require control methods to be tested beyond single-request prompts, specifically under multi-turn, long-horizon interaction.
- Treat role steering/negation/reinforcement/subspace control as candidate levers to evaluate, not settled mechanisms.
- Define validation that distinguishes genuine coherence/alignment improvement from benchmark artifacts.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 13 — *Basis of Confidence: Activation steering reinforcing role improves performance* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 209–221, `27:46–29:28` |
| Images | [platonic-representation-convergence-chart.png](assets/images/platonic-representation-convergence-chart.png), [activation-steering-role-chart.png](assets/images/activation-steering-role-chart.png) |
