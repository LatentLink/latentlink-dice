# DICE Evaluation Reference

## TA3 experiment patterns

| Experiment | Question | Inputs | Output | Success signal |
|---|---|---|---|---|
| Scalability | Can decentralized system handle more agents/interactions than centralized? | Complex missions: many agents; many interaction turns | Mission success rate (MSR) | Peer-to-peer coordination scales better than centralized orchestrator |
| Adaptability | Can it adapt to failures/disruptions better than centralized? | Simulated agents failing, compromised, going rogue | Time to recover to original MSR | Peer-to-peer consensus adapts better than centralized orchestrator |
| Resilience | Can agents stick to roles when disrupted? | Direct adversarial attack; misleading/conflicting info injection | Role coherence length in inference steps | Controller agents maintain coherence longer than base agents |

## DICE evaluation constraints to remember

- Simulation-only; coarse-grained simulation acceptable; physical platforms/hardware out of scope (`Q8`, `Q17`, `Q32`, `Q108`).
- Common simulation environment managed by TA3; open-source tools encouraged (`Q5`, `Q91`).
- Phase 1: primarily benign decentralization; Phase 2: adversarial robustness main focus (`Q26`).
- Agent counts correspond to formal evaluation settings per phase (`Q77`).
- Sparse communication, partial observability, degraded/comms-denied environments in scope (`Q72`, `Q73`, `Q97`).
- Attacks target local models/information received, not network infrastructure (`Q53`).
- Use cases must be DoW-relevant; TA3 approach general but implemented via use cases (`Q34`, `Q55`).
- Notional metrics (slide 16): agents 500→5K→100K; interactions 5K→50K→1M; failures/compromises 20% benign→20% Byzantine→33%; recovery O(N²)→O(N log N)→O(N); role coherence 1K→1K adversarial→10K adversarial; domains Physical+Social→+Cyber→+Cyber.
- Metrics are notional and may be refined with TA3 use cases; additional metrics (complexity of emergent teaming structures, novelty of adaptation strategies) are in scope.

## Validity checklist

- Is the metric observable and defined with unit/timebase?
- Are baselines/controls specified?
- Are failure/attack injections controlled and documented?
- Are simulation assumptions and fidelity limitations stated?
- Is there a risk of shared-prior amplification, ground-truth leakage, or metric gaming?
- Is reproducibility (seed/config/version) addressed?
- Is the success criterion decision-oriented and falsifiable?
