---
name: DICE Evidence Grounding
description: Verify DICE vault notes, claims, problem candidates, or specs against the slides, transcript, and Q&A. Use for source-grounding audits, citation/traceability checks, claim verification, contradiction detection, or vault maintenance.
---

# DICE Evidence Grounding

Audit claims and artifacts for **source fidelity, traceability, and evidential confidence**. Do not treat engineering extraction or a prior summary as a primary source.

## Read first

1. `AGENTS.md` — evidence rules, source authority, Q&A boilerplate caveat.
2. The artifact under review and the relevant vault section note(s).
3. Raw evidence:
   - `dice-vault/DICE/<section>/assets/transcripts/transcript.md`
   - `dice-vault/DICE/Q&A Clarifications.md` and `dice-vault/sources/programs-dice-q-a.pdf`
   - `dice-vault/sources/dice-proposers-day-2026.pdf`, `dice-vault/sources/dice-transcript.txt`
4. `references/evidence-checklist.md` in this skill directory.

## Workflow

1. **Define claim scope.** List the material claims in the target artifact (or identify the section/note to audit). Do not audit vague impressions; identify specific statements, citations, numbers, and implications.
2. **Trace each claim to source.** Locate slide/section, transcript timestamp/source line, Q-number, or explicit synthesis. Record:
   - source location
   - whether the source is slide, transcript, Q&A, or synthesis
   - exact support (quote/paraphrase)
   - confidence / ambiguity / conflict
3. **Apply source-quality checks.**
   - Separate **source reliability** from **information validity** (a good source can be wrong; a weak source can occasionally be right).
   - Check corroboration; flag circular reporting/citations; note missing evidence.
   - Preserve ASR uncertainty; flag slide/transcript discrepancies rather than silently resolving them.
   - For Q&A: distinguish explicit answers from generic boilerplate (“diverse approaches… encouraged”) and from BAA deferrals; generic answers are not endorsements.
   - Remember briefing details are superseded by the BAA and metrics are notional.
4. **Run a key-assumptions check.** List assumptions on which the claim/artifact depends; ask why each must be true, confidence level, what would invalidate it, and whether it is a key uncertainty. Compare competing interpretations when ambiguity matters.
5. **Assess impact and report.** Classify findings by severity: unsupported claim, wrong citation/timestamp, mis-citation of Q&A boilerplate as endorsement, missing important qualifier, omission, noise/redundancy, contradiction, broken link. Provide exact file/line references and concrete corrections.
6. If editing is requested, make minimal grounded fixes and re-verify relative links and timestamps. Keep layers distinct; do not introduce implementation recommendations.

## Output format

```markdown
## Evidence audit — <artifact>

### Findings
- [High/Medium/Low] `<path:line>` — <claim>. Source says <evidence>. Issue: <...>. Fix: <...>.

### Coverage
- Verified: <what checks passed>
- Gaps/deferred-to-BAA: <...>

### Key assumptions / uncertainties
- <assumption> — confidence — invalidator
```

## Guardrails

- Do not rubber-stamp; absence of a finding should be explicit only after checking source locations.
- Do not invent citations or infer what a source “probably meant” without marking it as synthesis/uncertain.
- Do not treat generic "diverse approaches encouraged" Q&A answers as explicit Yes/No.
- Do not modify `dice-vault/sources/` originals.
- Watch for noise: redundant restatements, meta-commentary, or filler that dilutes evidence.
