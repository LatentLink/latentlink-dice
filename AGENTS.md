# AGENTS.md — LatentLink-Dice

## Purpose of this repository

This workspace provides a **source-grounded synthesis of the DARPA DICE program** (Decentralized Artificial Intelligence through Controlled Emergence) based on the Proposers' Day briefing materials.

The primary job for an agent working here is to **identify problem domains, gaps, and unresolved engineering questions** that must be addressed to meet the DICE program objective. The vault records *what DARPA is asking to be solved* and the context around it; it does **not** select architectures or implementation approaches unless explicitly requested.

The workspace also contains **`docs/stack/` — the DICE Collective Tech Stack vault** — which maps DICE requirements/concepts into ten capability layers, layers' small package types, coverage traceability, missing-layer analysis, and visual stack diagrams. Use it to identify the area of expertise or stack layer a problem belongs to.

## Start here

1. `README.md` — workspace overview.
2. `dice-vault/DICE/Home.md` — presentation cover, program framing, and slide-order index for all 16 sections.
3. The relevant section note(s) under `dice-vault/DICE/<section>/` — each note combines slide content, transcript context, engineering extraction, and source traceability.
4. `dice-vault/DICE/Q&A Clarifications.md` — synthesized substantive clarifications from the program Q&A PDF, with question numbers.
5. `docs/stack/Home.md` — DICE Collective Tech Stack: stack layers, DICE requirement mappings, coverage matrix, missing-layer review, and visual aids.

## Project skills

Workspace-specific OpenCode skills live in `.agents/skills/`:

- `dice-problem-discovery` — discover/frame traceable DICE problem candidates from vault evidence.
- `dice-package-scoping` — turn problems into small, independently testable packages with contracts and boundaries.
- `dice-evidence-grounding` — verify claims/notes/specs against slides, transcript, and Q&A; audit citations and assumptions.
- `dice-evaluation-design` — design TA3-aligned evaluation plans, metrics, scenarios, and acceptance criteria.
- `dice-adversary-resilience-modeling` — derive DICE failure/adversary assumptions and resilience expectations.
- `dice-engineering-spec` — write minimal traceable package engineering specs (INCOSE/ISO 29148-style qualities).
- `first-principles-review` — deconstruct/challenge/reconstruct assumptions and define falsifying tests.

Use global skills (`brainstorming`, `writing-plans`, `tdd`, `code-review`, etc.) for general workflows; use the skills above for DICE-specific workflows.

## Where to look

All section folders live under `dice-vault/DICE/`. Use the engineering extraction in each note as the primary problem-space digest, then use transcript context and raw evidence for detail.

| If investigating… | Look at sections |
|---|---|
| Program objective, required properties, failure/adversary model | 01–03, 06–07 |
| TA1 — peer-to-peer coordination, distributed planning, consensus, mechanism design | 07–09, 12, 14 |
| TA2 — local inference control, role coherence, uncertainty/adversarial robustness | 07, 10–12, 14 |
| TA3 — Digital Society evaluation, scenarios, experiments, metrics | 13–15 |
| Notional metrics, scaling targets, phase expectations | 14 |
| Program structure, phases, schedule, award rules, BAA caveats | 15–16 |
| System/problem synthesis across areas | 03, 05, 07, 12 |
| Cross-cutting program clarifications, scope boundaries, Q&A details | `dice-vault/DICE/Q&A Clarifications.md` |
| Choosing an area of expertise / stack layer, scoping package-sized work, or mapping requirements to stack layers | `docs/stack/Home.md`, `docs/stack/<layer>/README.md`, `docs/stack/Coverage Matrix.md`, `docs/stack/Missing Layers.md` |

Evidence locations:

- Each section’s **slide content** and **engineering extraction**: `dice-vault/DICE/<section>/<section note>.md`
- Each section’s raw transcript block with timestamps: `dice-vault/DICE/<section>/assets/transcripts/transcript.md`
- Original images/diagram crops: `dice-vault/DICE/<section>/assets/images/`
- **Stack vault:** `docs/stack/` — start at `docs/stack/Home.md`; each layer README lists DICE mappings, interfaces, candidate package types, open questions, and source links.
- Original source material: `dice-vault/sources/`
  - `dice-proposers-day-2026.pdf`
  - `dice-transcript.txt`
  - `programs-dice-q-a.pdf` — original program Q&A; synthesized in `dice-vault/DICE/Q&A Clarifications.md` (many administrative/technical details still defer to the BAA).

## How section notes are structured

Each section note follows a consistent pattern:

- **Slide content** — reconstructed headings, bullets, tables, metrics, diagrams and original assets directly under the section title.
- **Transcript context** — timestamped quotes plus a synthesis of what the speaker adds beyond the slide.
- **Q&A clarifications** — short blockquote callout in each section note tying in relevant program Q&A answers with `Q<n>` citations.
- **Engineering extraction** — problem signals, requirements/constraints, metrics/evaluation needs, open questions, and implications for a future engineering spec (adapted to the slide).
- **Source traceability** — slide number, transcript line/time range, and asset references.

## Evidence rules

- **Source authority:** Slides, transcript, and Q&A are the source record. The briefing notes that the **BAA supersedes** the Proposers' Day presentation; treat briefing details as program context, not final contractual terms.
- **Keep layers distinct:** label or mentally separate what the **slide states**, what the **transcript adds**, and what is **engineering synthesis**. Do not present a synthesis as a direct DARPA requirement.
- **Cite evidence:** tie claims to a section note and, where relevant, slide number and transcript timestamp. Check `assets/transcripts/transcript.md` when exact wording matters.
- **ASR caution:** transcripts are automatic speech recognition; preserve uncertainty, bracket clarifications when needed, and flag slide/transcript discrepancies rather than silently resolving them.
- **Notional metrics:** metrics and phase targets are explicitly notional and may be refined/replaced based on selected TA3 use cases.
- **Q&A answers:** cite question numbers (`Q<n>`). Distinguish explicit answers from generic boilerplate (“diverse approaches that meet program objectives are encouraged”) and from BAA deferrals; generic answers are not explicit endorsements or requirements.
- **Candidate approaches are examples:** approaches listed on slides (e.g., auctions, consensus methods, activation steering) are illustrative existing methods/candidate directions, not mandated solutions.
- **Do not invent requirements** or add features/constraints without source support.
- **No implementation decisions in the vault** unless explicitly asked; the current vault is for program understanding, engineering extraction, and problem discovery.

## Problem-discovery workflow

When asked to identify problem domains or candidate problems:

1. **Anchor** the work in a DICE objective, TA, property, failure mode, or metric.
2. Read the relevant section note’s **slide content** and **engineering extraction**.
3. Read the **transcript context** and, for important claims, verify against the raw section transcript timestamps.
4. Cross-check **metrics, constraints, caveats, and program structure** (sections 14–16; `dice-vault/DICE/Q&A Clarifications.md` where relevant).
5. Frame a candidate problem with traceable evidence, why it is unresolved, constraints/failure conditions, and validation questions.
6. Avoid jumping to an architecture or implementation; identify what a future engineering spec must decide or prove.

## Problem candidate format

Use this format when asked to produce structured problem candidates. Do not create files/folders for problem outputs unless explicitly requested.

```markdown
### Problem candidate: <name>

- **DICE anchor:** <TA / property / metric / failure mode>
- **Problem statement:** <concise statement of the problem or gap>
- **Source evidence:** <section note(s), slide number(s), transcript timestamp(s)>
- **Why unresolved / gap:** <what current approaches or the briefing leave open>
- **Constraints and failure conditions:** <relevant DICE constraints, adversaries, metrics>
- **Open questions / validation:** <what must be determined or tested>
- **Related sections/assets:** <links or paths>
```

## Working conventions

- Preserve the source-grounded style and existing section template; avoid filler and redundant "slide reconstruction" wrappers.
- Keep original source files under `dice-vault/sources/` immutable.
- When editing notes or assets, verify relative links and asset references still resolve.
- Use the engineering extraction and transcripts as the context for **what DARPA is looking to solve**, not just as background reading.
