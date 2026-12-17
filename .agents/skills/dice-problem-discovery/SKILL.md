---
name: DICE Problem Discovery
description: Discover and frame DICE problem domains and candidate problems from the vault's slides, transcript, engineering extraction, and Q&A. Use when asked what DICE needs solved, to explore a TA/property/metric/failure mode, or to produce traceable problem candidates.
---

# DICE Problem Discovery

Turn DICE source evidence into **problem candidates** a future engineering spec or small package could address. This skill is for *problem framing*, not solution/architecture selection.

## Read first

1. `AGENTS.md` — workspace purpose, evidence rules, and output format.
2. `dice-vault/DICE/Home.md` — slide-order index and section map.
3. Relevant section note(s) under `dice-vault/DICE/<section>/`:
   - slide content, engineering extraction, transcript context, traceability
   - `assets/transcripts/transcript.md` when exact timing/wording matters
4. `dice-vault/DICE/Q&A Clarifications.md` — explicit answers, boilerplate caveats, unresolved tensions.
5. `references/method-and-template.md` in this skill directory for the full method/checklist.

## Workflow

1. **Clarify the anchor.** Identify the DICE objective, TA, property, metric, failure mode, or question being explored. If the user gave a broad topic, select the most relevant section(s) using `DICE/Home.md` and the `AGENTS.md` domain map. State your chosen scope in one line.
2. **Collect layered evidence.** Gather relevant slide claims, transcript additions, engineering extraction, and Q&A clarifications. Keep the layers distinct:
   - slide states
   - transcript adds (with timestamp)
   - Q&A clarifies (with `Q<n>`, noting explicit vs generic vs BAA-deferred)
   - engineering synthesis
3. **Check the evidence.** Verify important claims against the raw section transcript and Q&A note. Flag contradictions, ASR uncertainty, notional metrics, and BAA-dependent points. Do not silently resolve them.
4. **Frame from first principles.** Using the anchor evidence:
   - State the need as an **outcome**, not a solution.
   - List bedrock constraints, hard constraints, conventions, and assumptions.
   - Identify current-approach limits and the irreducible capability gap.
   - Derive what observable success and failure would look like.
   - Run the Heilmeier-style checks in `references/method-and-template.md`.
5. **Generate multiple candidates.** Produce more than one plausible problem framing when the evidence supports it (e.g., different bottleneck, failure class, or TA lens). Compare them; note what evidence would distinguish or falsify each. Do not settle on the first plausible framing.
6. **Triage and output.** Prioritize candidates by DICE relevance, evidence strength, independence/packageability, and uncertainty. Use the standard candidate template below.

## Output format

```markdown
### Problem candidate: <name>

- **DICE anchor:** <TA / property / metric / failure mode>
- **Problem statement:** <concise outcome-shaped statement>
- **Source evidence:** <section note(s), slide number(s), transcript timestamp(s), Q#>
- **Why unresolved / gap:** <what current approaches or the briefing leave open>
- **Constraints and failure conditions:** <relevant DICE constraints, adversaries, metrics>
- **Open questions / validation:** <what must be determined or tested>
- **Related sections/assets:** <links or paths>
- **Confidence:** <high / medium / low + why>
```

## Guardrails

- Do **not** jump to architecture, libraries, or implementation choices. If a candidate is really a solution in disguise, reframe it as a problem or assumption.
- Do **not** invent requirements, metrics, or capabilities not supported by the vault or Q&A.
- Cite section + slide/timestamp/Q-number for every material claim; distinguish direct evidence from synthesis.
- Treat slide candidate approaches as illustrative existing methods, not mandated answers.
- Keep package-sized independence in mind, but leave detailed scoping to `dice-package-scoping`.
- Ask at most one focused clarifying question only if the anchor/scope is genuinely unclear; otherwise state your assumption and proceed.
