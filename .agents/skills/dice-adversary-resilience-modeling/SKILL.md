---
name: DICE Adversary & Resilience Modeling
description: Build threat, failure, and resilience models for DICE problems, packages, or specs. Use when analyzing compromised/rogue/failed agents, conflicting information, broken links, adversarial perturbations, or resilience requirements.
---

# DICE Adversary & Resilience Modeling

Derive explicit **failure and adversary assumptions** and resilience expectations grounded in DICE's threat model. Do not assume attacks outside DICE's stated focus.

## Read first

1. `AGENTS.md` and `dice-vault/DICE/Q&A Clarifications.md`.
2. Section notes 03 (failure/conditions), 05 (limitations), 06 (controlled emergence/misbehavior), 07 (coordination/control), 13 (TA3 resilience experiments).
3. `references/dice-threat-model.md` in this skill directory.

## Workflow

1. **Scope the system.** Identify agents, data/information flows, shared plans/context, coordination/control surfaces, communication links, and evaluation/measurement layer relevant to the artifact.
2. **Enumerate DICE failure/adversary classes:**
   - agent failure / agent taken down / drop-off
   - compromised agent
   - rogue agent with misaligned instrumental goals
   - broken link / connection breakdown
   - conflicting information — benign (different observations) and malicious
   - adversarial attacks on local models and the information they receive
   - imperfect/sparse communications, partial observability, degraded/comms-denied conditions
   - adaptive/self-improving governance or coordination mechanisms as possible targets (assumptions to state)
3. **Map resilience level(s):**
   - policy-level (e.g., routing around compromised agents)
   - substrate-level (coupling/local rules tolerate adversarial inputs)
   - instrumentation-level (detection/measurement adapts)
   Note which levels are in scope for the package/problem.
4. **Build assumptions and boundaries.**
   - What is assumed about attack capability, knowledge, timing, and scale?
   - What is explicitly out of scope (e.g., attacks on underlying network infrastructure)?
   - What happens under sparse comms/partial observability?
   - What detection, containment, recovery, and mission alignment/role coherence expectations apply?
   - What is unknown/BAA-dependent?
5. **Connect to evaluation.** For each failure/adversary condition define a plausible scenario, observable signal, and metric/acceptance question; align with TA3 Experiment 2/3 patterns.
6. **Report** assumptions, threat scenarios, resilience expectations, open questions, and validation needs.

## Output format

```markdown
## Adversary & resilience model — <artifact>

- **Scope / assets / surfaces:** ...
- **Assumptions (in/out of scope):** ...
- **Failure & adversary scenarios:** table (condition, mechanism, impact, detection, resilience level, evaluation)
- **Containment/recovery expectations:** ...
- **Open questions / BAA-dependent items:** ...
```

## Guardrails

- Do not assume attacks on underlying network infrastructure are the focus; DICE focuses on local models/information (`Q53`).
- Do not treat Q&A boilerplate as acceptance of a specific attack model.
- Do not silently resolve fixed-model vs fine-tuning or other Q&A tensions; flag them.
- Keep benign vs malicious conflicting information distinct.
- Do not propose trust mechanisms/architecture; state requirements and open questions unless asked.
