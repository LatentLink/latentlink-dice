---
name: First-Principles Review
description: Apply first-principles deconstruction, assumption challenge, and reconstruction to a DICE problem, design, package, claim, or plan. Use to test whether a problem is real, reduce to fundamentals, surface hidden constraints, and find the smallest falsifying experiment.
---

# First-Principles Review

Use structured **deconstruct → challenge → reconstruct** reasoning to improve a problem framing or design, not to produce clever-sounding rhetoric.

## Read first

1. `AGENTS.md`.
2. The artifact under review; if DICE-related, the relevant section note(s) and `dice-vault/DICE/Q&A Clarifications.md`.
3. `references/first-principles-method.md` in this skill directory for assumption classes, Socratic probes, and decomposition-loss checks.

## Workflow

1. **State the goal as an outcome, not a solution.** Strip jargon; identify what success means for the DICE mission/need.
2. **Deconstruct into claims and assumptions.** List what the current framing/design assumes: constraints, mechanisms, timelines, agent behavior, resources, evaluation expectations. Include assumptions that feel obvious.
3. **Classify each assumption.**
   - **Bedrock:** physics, math, logic, or explicit DICE source fact.
   - **Hard constraint:** program/BAA/Q&A constraint, metric, safety/operational requirement.
   - **Convention:** inherited practice/preference that could change.
   - **Opinion/unknown:** untested guess requiring evidence.
4. **Challenge each assumption.**
   - Ask "How do I know this is true?", "What would have to be false?", "What would change my mind?", "Who decided this, and when?"
   - Mark evidence, confidence, and what would invalidate it.
   - Identify contradictions or tensions (e.g., fixed models vs adaptation, sparse comms vs local centralization).
5. **Reconstruct from what survives.** Build the minimal problem/capability statement from bedrock + hard constraints only; note which conventions earn their place.
6. **Check decomposition losses.** Look for interactions, feedback, emergent behavior, long-horizon drift, partial observability, sparse comms, and adversary behavior that reduction may hide.
7. **Define the smallest falsifying test.** State an experiment/evaluation/validation check with observable success/failure and what result would change the framing.
8. **Report** assumption table, revised framing, contested assumptions, open questions, and recommended next skill (`dice-problem-discovery`, `dice-evidence-grounding`, `dice-package-scoping`).

## Output format

```markdown
## First-principles review — <artifact>

### Goal as outcome
...

### Assumption audit
| Assumption | Class (bedrock / hard / convention / opinion) | Evidence | Confidence | Invalidator |
|---|---|---|---|---|

### Reconstructed framing
...

### Decomposition losses / interactions
...

### Smallest falsifying test
...

### Open questions / next step
...
```

## Guardrails

- First-principles reasoning does not override source evidence; for DICE claims, check the vault/Q&A rather than relying on intuition.
- Avoid theatrical 5-Whys or false-precision estimates; depth and evidence matter more than count.
- Do not drift into implementation/architecture choices; produce problem/assumption clarity.
- Preserve uncertainty; mark unverified assumptions explicitly.
