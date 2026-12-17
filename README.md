# LatentLink-Dice

Workspace for a source-grounded reconstruction of the DARPA DICE (Decentralized Artificial Intelligence through Controlled Emergence) Proposers' Day program briefing.

## What this workspace provides

- **`dice-vault/`** — an Obsidian vault synthesizing the DICE presentation from the slides, transcript, and Q&A material.
  - `dice-vault/Home.md` — vault entry point.
  - `dice-vault/DICE/` — one folder and section note per slide section (slides 3–18), in presentation order. Each section combines slide content, transcript context with timestamps, engineering-relevant extraction, and source traceability.
  - `dice-vault/DICE/Home.md` — presentation cover, program framing, and ordered section index.
  - `dice-vault/DICE/Q&A Clarifications.md` — synthesized substantive clarifications from the program Q&A PDF.
  - `dice-vault/DICE/*/assets/` — original slide images and per-section transcript excerpts.
  - `.agents/skills/` — workspace-specific OpenCode skills for problem discovery, package scoping, evidence grounding, evaluation design, adversary/resilience modeling, engineering specs, and first-principles review.
  - `docs/stack/` — DICE Collective Tech Stack vault: layer-by-layer concept/type map with DICE requirement mapping, coverage matrix, missing-layer review, and stack illustrations. Start at `docs/stack/Home.md`.
  - `dice-vault/sources/` — original source material:
    - `dice-proposers-day-2026.pdf`
    - `dice-transcript.txt`
    - `programs-dice-q-a.pdf`

## Purpose and scope

The vault reconstructs what the DICE program presentation states so it can inform a future engineering specification. It does **not** make implementation or architecture decisions.

## Getting started

- **DICE reconstruction:** open `dice-vault/` in Obsidian, or start at `dice-vault/DICE/Home.md`.
- **Stack / area-of-expertise map:** open `docs/stack/` in Obsidian, or start at `docs/stack/Home.md`.
- **Agent orientation:** see `AGENTS.md`, including project skills under `.agents/skills/`.
