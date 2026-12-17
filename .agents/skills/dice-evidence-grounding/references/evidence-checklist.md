# Evidence Grounding Checklist

Method synthesized from quality-of-information checks, key-assumptions checks, requirements traceability, and evidence-based engineering practice.

## Source types and rules

| Layer | Use | Caution |
|---|---|---|
| Slide content | Direct program claims, metrics, terminology | Reconstructed; verify against PDF where needed |
| Transcript | Context, examples, caveats, speaker nuance | ASR errors; preserve uncertainty/fix with brackets |
| Q&A clarifications | Clarifications and scope constraints | Some are boilerplate/BAA deferrals; check answer type |
| Engineering extraction | Synthesis/problem-space digest | Not a primary source; can contain inference |
| BAA | Supreme authority over briefing details | Not in vault except Q&A references; flag BAA-dependent gaps |

## Quality-of-information / key-assumptions checklist

- What is the source? What is its access/basis? Is the information consistent with other sources?
- Is evidence corroborated? Is there circularity?
- Was ambiguous information interpreted carefully, or over-read?
- What key assumptions underlie the claim? Are they bedrock, hard constraint, convention, or opinion?
- What is the confidence? What would invalidate the claim?
- What evidence is missing that we would expect if the claim were true?
- Is any Q&A answer explicit, boilerplate, or deferred to BAA?
- Are notional targets marked notional? Are Q&A boilerplate answers not treated as endorsements?
- Do slide/transcript/Q&A disagree? Flag rather than silently harmonize.

## Citation conventions

- Section note path + slide number where applicable.
- Transcript timestamp `[mm:ss]` and/or source line range.
- Q&A question number `Q<n>`; mark unnumbered follow-ups accurately.
- Link/asset paths verified relative to the note.

## Edit hygiene (when fixes requested)

- Make the smallest correction; preserve source-grounded style and template.
- Remove noise/redundancy rather than adding more summary.
- Verify markdown/image links and quote ranges after editing.
- Never alter original source files under `dice-vault/sources/`.
