---
title: "Notional Program Metrics"
slide: 16
section: "14 Notional Program Metrics"
source: "Proposers' Day slides, slide 16"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, metrics, targets]
---

# Notional Program Metrics

The program will refine and augment these **notional** metrics with **use-case-specific metrics** based on selected TA3. These metrics highlight the key dimensions of interest and the expected scaling in the program. Other metrics such as **complexity of emergent teaming structures** and **novelty of adaptation strategies** are in scope and welcome in proposals.

## Metrics table

| Technical Area | Metric | Phase 1 (9 months) Decentralization | Phase 2 (15 months) Robustness | Phase 3 (12 months) Scale |
|---|---|---|---|---|
| **TA1: Peer-to-Peer Coordination** | Number of agents | 500 | 5K | 100K |
| | Number of interaction steps | 5K | 50K | 1M |
| | Number of failures or compromises | 20% benign | 20% Byzantine | 33% |
| | Time to recover to original MSR where N is number of agents | O(N²) | O(N log N) | O(N) |
| **TA2: Local Inference Control** | Role coherence length in inference steps with and without adversarial attacks | 1K | 1K with adversarial attack | 10K with adversarial attack |
| **TA3: Test and Evaluation** | Domains and reasoning scenarios | Physical + Social | Physical + Social, Cyber | Physical + Social, Cyber |

> **Q&A clarifications:** Phase agent-count figures directly correspond to formal evaluation settings (`Q77`); time horizons are expressed in inference steps, not clock time (`Q50`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "I hinted at the program metrics and goals earlier. This is a chart which makes it much more explicit. I will emphasize that these are notional program metrics. We do expect that based on the TA3 use case, we will revise them. But it will give you a general direction of what DICE really cares about. ... What is our intent in building [the] DICE network? ... The first is scalability. Early on in the program, the focus will be in understanding the benefit of decentralization. So we [are] not going for really large scale for the first phase. We will focus on just having something around 500 agents and ... 5,000 interactions between them. We would also want the communication to be somewhat sparse. So we'll start with order n squared earlier because then each agent is able to talk to every other agent and iterate. And in terms of adversary robustness we will not really inject any adversary noise in the first phase; focus just on benign evolution." — `[34:39–35:49]`

> "We expect that the TA3 environment will basically look at physical and social aspects of how agents interact with each other ... focused on reasoning [and] planning. I will emphasize that for the environment that we look at for TA3 we don't really want very high fidelity physics because that will inhibit how much scale we can see in terms of agent-to-agent interaction. What we're looking for are physical domains but with a reasonable level of fidelity of physics which allows us to keep the focus on understanding the capability of these agents to interact [and] reason together." — `[35:49–36:20]`

> "Phase two will be focused on robustness. We will have some scale improvement but now we'll start adding adversarial noise. And phase three is now going to be on scale where we will actually get to the final target of hitting 100,000 agents and a million interactions. In terms of communication what we expect is that initially, yes, we could start with agent-to-agent conversation and everybody talks for n iterations, but then by the second phase at least we will have these agents discover they can find spanning trees in the network and utilize that to get to order n log n kind of complexity of interaction. And then if we can hit closer to order n by phase three, that's when we will realize that we really have a decentralized peer-to-peer coordination system which can scale as we keep adding more and more nodes. ... [Like] the internet which benefits from all these local decentralization policies. ... With respect to adversarial robustness as well, we'll look at longer time horizons as we get to phase three." — `[36:26–37:29]`

**What the transcript adds:**

- **Explicitly notional:** the table is a direction, to be revised with selected TA3 use cases.
- **Phase 1** focuses on demonstrating the benefit of decentralization and **benign evolution**, not adversarial stress; 500 agents / 5K interactions; sparse communication; initial O(N²) all-pairs interaction is expected.
- **Phase 2** raises scale, introduces **adversarial noise/robustness**, and communication is expected to improve toward **O(N log N)** (e.g., via spanning trees).
- **Phase 3** targets 100K agents and 1M interactions; communication closer to **O(N)**; longer-time-horizon robustness.
- TA3 simulation favors **reasonable-fidelity physical domains** over high-fidelity physics to preserve scale; starts with physical + social, adds cyber in phase 2, retains all three in phase 3.
- Transition/internet analogy: scalability should come from decentralized/local policies.

Full raw excerpt: [Section 14 transcript](assets/transcripts/transcript.md) (source lines 260–282, `34:39–37:29`).

## Engineering extraction

### Target dimensions (notional)

The table above is the canonical statement of all notional values. Additional metrics explicitly called out as in scope: **complexity of emergent teaming structures** and **novelty of adaptation strategies**.

### Requirements implied

- Design must target **scalable communication/interaction complexity**: all-pairs baseline toward O(N log N) and ultimately near-linear O(N).
- The system must be evaluated across **benign and adversarial** regimes, with progressively higher compromise fractions.
- Evaluation must support **physical, social, and cyber** reasoning scenarios.
- Long-horizon **role coherence** must be measured with and without adversarial attacks.
- Recovery measurement must be expressed against **original MSR**.

### Open questions for a future engineering spec

- What exactly do the percentages for "number of failures or compromises" measure — fraction of agents, events, or missions?
- What **Byzantine** behavior model and threshold are assumed (e.g., ≤1/3)?
- What is the formal definition of **Mission Success Rate (MSR)**?
- What unit/timebase does "time to recover" use — interaction steps, wall-clock time, or rounds?
- What is an **interaction step**, and how is sparsity enforced/measured?
- How is **role coherence length in inference steps** measured under attack?
- How are "complexity of emergent teaming structures" and "novelty of adaptation strategies" operationalized?
- How will use-case-specific metrics from TA3 be incorporated and compared with notional metrics?
- Are notional targets requirements, evaluation thresholds, or aspirational?

### Implications for the future spec

- Carry the notional target table as **evaluation targets/traceability**, clearly marked notional until TA3 use cases refine them.
- Specify metrics for scale, interaction complexity, compromise tolerance, recovery scaling, role coherence, and domain coverage.
- Require testing across benign→Byzantine→33% regimes and long-horizon adversarial conditions.
- Design TA3/evaluation scenarios for physical, social, and cyber domains with scalable coarse-grained simulation.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 16 — *Notional Program Metrics* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 260–282, `34:39–37:29` |
| Images | None on this slide |
