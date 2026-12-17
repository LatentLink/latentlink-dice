---
title: "DICE Program"
slide: 18
section: "16 DICE Program"
source: "Proposers' Day slides, slide 18"
transcript: "assets/transcripts/transcript.md"
status: reconstructed
tags: [dice, section, slide, program-structure]
---

# DICE Program

## Three Phases and Three Technical Areas

**Three Phases** – Phase I (9 months); Phases II (15 months) and Phase III (12 months)

**Three Technical Areas (TAs)**

- **TA1:** Peer-to-peer coordination for self-organization
- **TA2:** Local inference control
- **TA3:** Test and evaluation

## Anticipate multiple awards

- Proposals addressing **TA1 and TA2 must be an integrated proposal**.
- Proposers may submit multiple proposals; however, proposers selected for award in **TA3 as prime will not be selected for award in TA1/TA2**.

## Government Response to Questions Session

- Questions can be submitted until 11:30am to **DICE@darpa.mil**
- Questions will be answered during Q&A session (`1:00pm–2:00pm`)

## Online Material

- DARPA Program Page: `https://www.darpa.mil/research/programs/decentralized-artificial-intelligence-through-controlled-emergence`
- Copy of Proposers' Day Presentations
- Frequently Asked Questions (FAQs)

> **Q&A clarifications:** The program starts as a fundamental science program (`Q74`); TA1+TA2 must be one integrated proposal with partial awards unlikely (`Q30`, `Q61`), while teaming can split coordination and control pieces (`Q64`); TA3 prime may not even sub on TA1/TA2 (`Q59`); a PI/Co-PI cannot perform with more than one awardee (`Q9`); teams may apply to both TA1/TA2 and TA3 and work on whichever they are selected for (`Q46`, `Q71`); organizations may be on multiple TA1–TA2 teams (`Q63`, `Q68`); model/agent vendors may be subs/teammates (`Q62`); government performers assist with TEV&V (`Q16`); simulation-only scope excludes physical platforms/hardware (`Q8`, `Q17`); no GFE for compute, and non-latest closed models are expected to support heterogeneity (`Q42`, `Q56`, `Q89`, `Q96`, `Q106`); no model parameter constraints (`Q43`); diverse/hybrid approaches and multi-organization teams are acceptable (`Q7`); no additional program-specific restrictions on open-source/third-party software source/country (`Q18`). See [[DICE/Q&A Clarifications|Q&A Clarifications]].

## Transcript context

> "Just a highlight of the key program structure ... there are three phases: a 36-month program. The first phase is nine, the second is 15; at the end of second phase we have a down-select; the third phase of 12 months. There are three TAs: technical area one focused on self-organization through peer-to-peer coordination; technical area two which will focus on local inference control; and TA3 which is going to be looking at evaluation. tier 1 [TA1], TA2 proposals have to be joint ... organizations which will be selected for TA3 will not be able to perform on tier 1 [TA1], TA2 for obvious reasons — there will be conflict of interest." — `[40:17–41:06]`

> "There's an obvious question ... where's the BAA? So the BAA will come next week most likely, and everything in the BAA will supersede whatever I said today. So to summarize ... we do expect [the] commercial world to build better AI agents, to create better technologies, which will be able to orchestrate them into very useful multi-agentic systems. Where DICE stands out is in its effort to look at those applications where workflows are not available, where the environment is really dynamic, and you need to exploit the cognitive agility that these agents provide to be able to ... create really effective intelligent AI teams. That is the primary focus of DICE." — `[41:14–42:02]`

**What the transcript adds:**

- Program duration is **36 months**: 9 + 15 + 12 months, with a down-select at the end of Phase 2.
- TA definitions are repeated in the closing summary.
- Joint TA1/TA2 proposals and TA3 conflict-of-interest rule are stated explicitly.
- **BAA supersession:** everything said in the Proposers' Day briefing is superseded by the BAA.
- Closing focus: DICE targets applications where **workflows are not available** and the environment is dynamic, exploiting agents' **cognitive agility** to create effective intelligent AI teams — distinct from commercial orchestration of agents.

Full raw excerpt: [Section 16 transcript](assets/transcripts/transcript.md) (source lines 303–316, `40:17–42:02`).

## Engineering extraction

### Program framing

- DICE is organized into **three technical areas**:
  - **TA1:** peer-to-peer coordination for self-organization
  - **TA2:** local inference control
  - **TA3:** test and evaluation
- Delivery is structured in three phases (9/15/12 months) with a **Phase 2 down-select**.
- TA1 and TA2 must be proposed and pursued as an integrated effort; TA3 prime performers are excluded from TA1/TA2 awards to avoid conflict of interest.

### Closing scope statement

- DICE focuses on **workflow-free**, **dynamic** application settings where agents' **cognitive agility** must be exploited to form effective intelligent AI teams.
- Commercial orchestration of improved agents is acknowledged as expected progress; DICE's distinguishing scope is decentralized self-organizing collectives in complex, dynamic missions.

### Constraints and caveats

- All details from the Proposers' Day presentation are **superseded by the BAA**; the briefing is program context, not final contractual/legal terms.
- Questions/answers and online material were directed to the DICE program page, presentation copy, and FAQs.

### Open questions for a future engineering spec

- What exact application/use-case criteria qualify as "workflows are not available" and dynamic enough to require DICE-style decentralization?
- How should the integrated TA1/TA2 system be organized and evaluated against the Phase 2 down-select?
- What deliverables and interfaces are expected from TA3's evaluation framework for external/open participation?
- Which BAA-specified requirements and metrics supersede the notional ones from the briefing?

### Implications for the future spec

- Frame the spec around **integrated peer-to-peer coordination + local inference control + evaluation**, respecting the three-TA structure.
- Explicitly target **workflow-free dynamic missions** and **cognitive agility**, not static workflow orchestration.
- Mark briefing-derived details as subject to **BAA supersession**.
- Design for staged phase evaluation and TA1/TA2/TA3 separation of concerns.

## Source traceability

| Source | Reference |
|---|---|
| Slide | Proposers' Day 2026, slide 18 — *DICE Program* |
| Transcript | [transcript.md](assets/transcripts/transcript.md), source lines 303–316, `40:17–42:02` |
| Images | None on this slide |
