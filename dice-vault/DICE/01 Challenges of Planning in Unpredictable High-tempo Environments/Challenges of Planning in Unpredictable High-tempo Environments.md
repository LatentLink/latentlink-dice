---
title: "Challenges of Planning in Unpredictable High-tempo Environments"
slide: 3
section: "01 Challenges of Planning in Unpredictable High-tempo Environments"
source: "Proposers' Day slides, slide 3"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, problem-context]
---

# Challenges of Planning in Unpredictable High-tempo Environments

> **Slide subtitle:** Beyond human-directed orchestration and centralized planning

### Illustrated mission settings

**1. Disaster response — earthquake relief**

![Soldiers unloading relief supplies from a helicopter](assets/images/haiti-earthquake-relief.png)

*Relief operations after the 2010 Haiti earthquake: personnel unloading supplies beside a helicopter. Slide source: Wikimedia Commons.*

**2. Disaster response — wildfire**

![Night-time wildfire burning near buildings and a road](assets/images/palisades-fire.png)

*The Palisades Fire: an uncontrolled, rapidly changing incident environment. Slide source: Wikipedia.*

**3. Future contested environment**

![AI-generated depiction of an AI-powered battlefield spanning land, air, sea and space](assets/images/ai-battlefield-illustration.png)

*AI-generated depiction of an AI-powered battlefield with networked drones, satellites, ground robots, vessels and installations.*

> **Q&A clarifications:** The Q&A states that the use case must be **DoW-relevant** (`Q34`); physical platforms and real-world experiments are out of scope (`Q8`, `Q17`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

The speaker opens the technical part of the briefing by naming the program and then frames the problem using the two mission settings shown on the slide.

> "And now we get to the fun part of the proposal state. The technical description of the program. The program is TIC [DICE]. That st that stands for decentralized artificial intelligence through controlled emergence." — `[00:00–00:08]`

> "Now if you look at how we execute uh DOW missions or for that matter how we respond to natural disasters whether they are earthquakes or forest fire our approach to execute complex missions has heavily relied on meticulous human orchestration and planning. And while this has been very effective in the past it is too slow, too rigid and too fragile for the dynamic and rapidly evolving environment that we face today." — `[00:12–00:36]`

**What the transcript adds:**

- The slide's mission examples are explicitly **DoW missions** and **natural-disaster response** (earthquakes, forest fires).
- The historical reliance on **meticulous human orchestration and planning** was *very effective in the past*; the problem is not that it never worked, but that it no longer fits today's environment.
- The speaker gives three concrete shortcomings of the current approach: **too slow**, **too rigid**, and **too fragile**.
- The environment is characterized as **dynamic and rapidly evolving**.

Full raw excerpt: [Section 01 transcript](assets/transcripts/transcript.md) (source lines 0–5, `00:00–00:36`).

## Engineering extraction

### Problem signals

- **Operational settings:** the approach must cover DoW missions and disaster-response operations (e.g., earthquakes, wildfires). (`[00:12–00:20]`)
- **Planning paradigm to move beyond:** human-directed orchestration and centralized planning. (slide subtitle)
- **Current-approach limitations:** too slow, too rigid, too fragile for dynamic and rapidly evolving environments. (`[00:29–00:36]`)
- **Environmental characterisation:** unpredictable, high-tempo, dynamic, rapidly evolving. (slide heading; `[00:36]`)

### Constraints and non-goals

- Do not assume a stable, slow-changing environment in which meticulous pre-planning remains sufficient.
- Human-directed orchestration and centralized planning are the baseline being challenged, not the target operating model.
- No quantitative thresholds or metrics are stated on this slide; "slow", "rigid" and "fragile" are qualitative and must be operationalised later.

### Open questions for a future engineering spec

- What mission classes, operational tempos, and environment-change rates must the system support?
- How should "too slow" be measured — e.g. planning latency, decision turnaround, or reaction to environmental change?
- How should "too rigid" and "too fragile" be turned into testable properties (replanning ability, graceful degradation, recovery from losses/disruption)?
- What remains human-directed versus delegated under the heading "beyond human-directed orchestration and centralized planning"?
- Which concrete mission scenarios (the three pictured settings or variants) should serve as reference scenarios?

### Implications for the future spec

- Define an **environment and mission envelope** covering dynamism, tempo, and the contested/disaster-response setting before selecting coordination or control mechanisms.
- Treat **planning/coordination latency**, **adaptability to change**, and **fragility under disruption** as first-class design concerns, not afterthoughts.
- Establish reference scenarios around the three slide panels — relief logistics, wildfire response, and AI-enabled contested operations — so later requirements can be tested against them.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 3 — *Challenges of Planning in Unpredictable High-tempo Environments* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 0–5, `00:00–00:36` |
| Images | [haiti-earthquake-relief.png](assets/images/haiti-earthquake-relief.png), [palisades-fire.png](assets/images/palisades-fire.png), [ai-battlefield-illustration.png](assets/images/ai-battlefield-illustration.png) |
