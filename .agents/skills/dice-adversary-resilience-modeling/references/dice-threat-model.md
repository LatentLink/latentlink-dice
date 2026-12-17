# DICE Failure & Adversary Reference

## Failure/adversary conditions in DICE sources

- Slide 5 labels: Compromised; Failure; Rogue; Conflicting Information; Broken Link; plus further conditions (`……`).
- Slide 5 properties: Resilient — tolerates uncertainty and survives agent drop-offs under contested and degraded conditions.
- Slide 7: compromise of one agent cascades/infects entire MAS; larger MAS spreads faster.
- Slide 8: misaligned emergent behaviors, drift, leakage of API keys; entropy increase in isolated self-evolving collectives.
- Slide 9/10: fault-tolerant consensus for resilient fusion of context in presence of conflicting information and compromised agents; prevent propagation of corrupted information.
- Slide 13 TA3: Experiment 2 inputs = simulated agents failing, compromised, going rogue; Experiment 3 inputs = direct adversarial attack, misleading/conflicting information injection.
- Slide 14: coordination/control must handle compromised/rogue agents and coherence loss; peers may monitor/control agents.

## Q&A clarifications

- `Q53`: focus is attacks targeting local models and information they receive, not network infrastructure.
- `Q15`: several broad adversarial models focused on manipulating information and behavior.
- `Q13`: resilience in scope at policy, substrate, and instrumentation levels.
- `Q28`: proposals may describe assumptions including attack models for adaptive/self-improving coordination.
- `Q72`, `Q73`, `Q97`: sparse communication, partial observability, comms-degraded/denied environments in scope.
- `Q26`: Phase 1 benign decentralization; Phase 2 adversarial robustness main focus.
- `Q11`: controlled emergence = mission alignment/role coherence within bounds, statistical guarantees not strict determinism.
- `Q95`: underlying models fixed; learning via adaptor-controlled memory (tension with fine-tuning questions Q24/Q25 unresolved).

## Resilience-level mapping (use as a checklist)

| Level | Meaning | Example question |
|---|---|---|
| Policy | Rules/decisions at agent or coordination layer tolerate bad peers | How are compromised/rogue agents detected, isolated, or routed around? |
| Substrate | Coupling/local update rules tolerate adversarial inputs | How do local rules/fusion behave under misleading/conflicting inputs? |
| Instrumentation | Measurement/monitoring detects drift/attack and adapts | What signals expose compromise, drift, or conflicting evidence? |

## Avoid

- Inventing specific threat actors/capability levels not in sources.
- Treating "network infrastructure attacks" as the primary DICE threat.
- Assuming trust without source support; state assumptions.
