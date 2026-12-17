# Method — DICE Problem Discovery

Method synthesized from DARPA's Heilmeier Catechism, first-principles deconstruct/challenge/reconstruct, and structured evidence practices.

## Heilmeier-inspired checks

Use these to test whether a problem framing is real and well-posed (adapt wording to the DICE source; do not add cost/schedule claims not in the vault):

1. What are you trying to do? State the objective in plain language, no jargon.
2. How is it done today, and what are the limits of current practice?
3. What is new or missing in the approach, and why might it succeed now?
4. Who cares? What difference does success make for the DICE mission?
5. What are the risks and unknowns?
6. What are the mid-term and final "exams" that would show success?

## First-principles framing loop

1. **Deconstruct** the problem into claims/assumptions.
2. **Challenge** each claim:
   - Bedrock: physics/math/observed fact or explicit DICE source constraint.
   - Hard constraint: program rule, BAA/Q&A constraint, metric, safety/operational condition.
   - Inherited convention: assumed because others do it, not required by DICE.
   - Opinion/guess: needs a test or source.
   - Useful questions: "How do I know this is true?", "What would have to be false?", "What would change my mind?"
3. **Reconstruct** the minimal problem statement from what survives.
4. **Check decomposition losses:** interactions, feedback, emergence, partial observability, sparse communication, adversarial behavior, and long-horizon drift can be lost when splitting a problem into parts.

## Evidence hierarchy for this vault

- **Direct slide content** — what was presented; check the slide reconstruction.
- **Transcript context** — spoken elaboration, examples, caveats; ASR, so verify when exact wording matters.
- **Q&A clarifications** — check `dice-vault/DICE/Q&A Clarifications.md`; distinguish explicit answer vs generic "diverse approaches encouraged" boilerplate vs BAA deferral.
- **Engineering extraction** — prior synthesis; useful orientation, not a primary source.
- **Original sources** — `dice-vault/sources/` (slides PDF, transcript, Q&A PDF).
- **Authority:** briefing is superseded by the BAA where they differ; metrics are notional.

## Candidate quality checklist

- Outcome-shaped (not solution-shaped).
- Anchor traceable to DICE sources.
- Constraints and failure conditions explicit.
- Distinguishes what is known from what is assumed/unknown.
- Falsifiable or testable via a concrete evaluation/validation question.
- Packageable independently or explicitly notes coupling.
- Identifies what a future engineering spec must decide.

## Avoid

- Single-answer bias: generating only the first plausible framing.
- Treating generic Q&A boilerplate as DARPA endorsement.
- Turning a proposed mechanism from a slide into a requirement.
- Unsupported numbers or invented metrics.
- Re-stating the whole section instead of extracting the problem.
