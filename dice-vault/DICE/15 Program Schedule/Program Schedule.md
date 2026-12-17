---
title: "Program Schedule"
slide: 17
section: "15 Program Schedule"
source: "Proposers' Day slides, slide 17"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, schedule, milestones]
---

# Program Schedule

![Program schedule: three phases across TA1, TA2 and TA3, with milestones, tests, months 1–36 and FY27–FY29](assets/images/program-schedule-diagram.png)

*Original slide schedule diagram. Months 1–36 span FY27–FY29: Phase 1 Decentralization (9 months), Phase 2 Adversarial Robustness (15 months), Phase 3 Scaling (12 months).*

## Schedule summary from the slide

| Phase | TA1: Peer-to-Peer Coordination | TA2: Local Inference Control | TA3: Test and Evaluation |
|---|---|---|---|
| **Phase 1: Decentralization (9 months)** | Distributed mission decomposition; mechanism design | Continuous role alignment | Multi-agent simulation |
| **Phase 2: Adversarial Robustness (15 months)** | Scale distributed planning and adaptation; scale mechanism; robust consensus | Role discovery and realignment; adversarial robustness and reputation | Scale physical; add cyber simulation as another domain |
| **Phase 3: Scaling (12 months)** | Scale planning/adaptation; accelerate recovery; scale consensus mechanisms | Role refinement; peer consensus reputation | Cyberphysical simulation |

**Timeline boundaries:** Phase 1 spans months 1–9; Phase 2 spans months 10–24; Phase 3 spans months 25–36. **Phase 2 Kickoff** sits at the Phase 1/Phase 2 boundary (month 10, tests row); the red **down-select of TA1/TA2 teams based on play-offs** marker appears near the end of Phase 2 (around month 24).

**Milestones and tests shown on the timeline:**

- **Phase 1:** Kick-off; Sim Release 1; Sim Release 2; Baseline; Public leaderboard; DICE team vs orchestration MAS (4 play-offs); tests include self-eval.
- **Phase 2:** Sim Release 3 (adapt); Sim Release 4 (robust); Sim Release 5 – Final Phase 2 release; Evals; DICE team vs team; down-select of TA1/TA2 teams based on play-offs.
- **Phase 3:** Sim Release 6; Final Sim Release; Transition-readiness demonstrating use-cases; Final leaderboard eval; Evals; Team vs team.

> **Q&A clarifications:** Phase 1 evaluations focus primarily on benign decentralization and Phase 2 on adversarial robustness (`Q26`); the down-select is planned at the end of Phase 2 (`Q9`, `Q63`); the BAA provides the formal timeline (`Q91`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "This is the rough schedule. It will be part of the BAA as well. And I will emphasize ... whatever is in the BAA supersedes what I'm telling you today." — `[37:35–37:43]`

> "Phase one is going to focus on establishing that decentralization benefits in some use cases and is much more effective than a centralized approach. I will state that obviously not all problems out there will actually require or benefit from a decentralized approach. Finally, what we end up as a multi-agentic system would be a hybrid of orchestration through workflows and DICE kind of decentralized approaches. But in this program as a research program, we will try to find those use cases ... what's the criteria of an application which actually benefits from decentralization — and phase one is going to focus on that." — `[37:43–38:23]`

> "Phase two will look at adversary robustness, and in phase one we will use a baseline which would be a centralized state-of-the-art multi-agentic system to compare all our DICE systems, but in phase two we will have team versus team competitions. Expectation is that by phase two we would have already established that for this application, for these use cases, the centralized multi-agentic systems are not good enough. So we'll switch to using our own DICE teams to compete with each other. There will be a down select at the end of phase two based on these tournaments ... Phase three then ... we will go ahead and try and see how much we can scale ... looking at larger and larger more complex missions." — `[38:30–39:26]`

> "Something which we are doing differently here than other DARPA programs ... is that we're going to make our evaluation open. So TA3 performers will need to release their evaluation framework publicly so that those teams which are not part of [the] program can also attempt to solve it. And this will make sure that we as a program don't get ourselves into a silo [and] continue interaction with the outside AI world..." — `[39:26–40:05]`

**What the transcript adds:**

- The schedule is **superseded by the BAA**.
- **Phase 1** establishes where decentralization actually beats centralized approaches and identifies **criteria/use cases** where decentralization is beneficial; not all problems benefit.
- Final deployments are expected to be a **hybrid** of workflow orchestration and DICE decentralized approaches.
- **Phase 1 baseline:** centralized state-of-the-art multi-agent system.
- **Phase 2:** adversarial robustness; **team-vs-team** competitions among DICE teams; down-select at end of Phase 2 based on tournaments.
- **Phase 3:** selected teams scale to larger, more complex missions.
- **Open evaluation:** TA3 performers must publicly release the evaluation framework so external teams can compete/participate; intended to prevent insularity.
- The speaker expects the performer base to remain competitive even under open competition from outside the program.

Full raw excerpt: [Section 15 transcript](assets/transcripts/transcript.md) (source lines 283–302, `37:35–40:05`).

## Engineering extraction

### Program-stage obligations visible in the schedule

- TA1/TA2/TA3 evolve together across three phases:
  - basic decomposition/mechanism/role alignment/multi-agent sim → scaled/robust consensus + role discovery/realignment/adversarial robustness/cyber domain → near-linear scale, accelerated recovery, role refinement, peer consensus reputation, cyberphysical sim.
- Simulation releases are staged alongside evaluations:
  - Phase 1: Releases 1–2 + public leaderboard + DICE vs orchestration MAS play-offs
  - Phase 2: Release 3 (adapt), Release 4 (robust), Release 5 (final Phase 2)
  - Phase 3: Release 6 + final Sim + transition-readiness use cases
- Evaluation compares DICE systems against a **centralized state-of-the-art MAS baseline** in Phase 1, then **team-vs-team** in Phases 2–3; down-select follows Phase 2 play-offs.
- TA3 evaluation framework must be **released publicly**.

### Constraints / caveats

- Dates, months, releases, and milestones are **program schedule statements from the slide**; the BAA is authoritative and supersedes the briefing.
- Not all missions/applications benefit from decentralization; Phase 1 must identify use-case criteria.
- Final systems are anticipated as hybrids with workflow orchestration, not pure decentralized replacement.

### Open questions for a future engineering spec

- What does "transition-readiness demonstrating use-cases" require in concrete system terms?
- What are the evaluation/leaderboard submission and reproducibility contracts?
- How are "simulation release" capabilities and test suites versioned across performers?
- How are play-offs, baselines, and down-select decisions structured for fairness/reproducibility?
- What threshold defines a use case as benefiting from decentralization?

### Implications for the future spec

- Track the schedule as **program context/evaluation gates**, keeping BAA supersession explicit.
- Design for staged capability maturation: simulation, adversarial robustness, then scale.
- Include external/open evaluation hooks and reproducible comparison against centralized and peer baselines.
- Support the expected hybrid of workflow orchestration and decentralized autonomous coordination.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 17 — *Program Schedule* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 283–302, `37:35–40:05` |
| Images | [program-schedule-diagram.png](assets/images/program-schedule-diagram.png) |
