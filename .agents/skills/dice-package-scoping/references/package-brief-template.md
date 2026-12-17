# Package Scoping Reference

## Modularity principles

- **Information hiding / change-based decomposition (Parnas):** each module/package should hide a design decision likely to change; its interface should reveal as little as possible about internals.
- **High cohesion, loose coupling:** keep related responsibilities together and minimize dependencies between packages.
- **Boundary losses:** decomposition can hide interactions and create unknowns at interfaces; specify assumptions, tolerances, and feedback/observability at boundaries.
- **DICE constraints to surface at boundaries:**
  - heterogeneous agents provided by TA3; open-weight vs closed-model access
  - sparse communication / partial observability / degraded comms
  - local adaptor / coordination-control separation or coupling as relevant
  - controlled emergence within mission alignment and role-coherence bounds
  - TA3 evaluation/metrics and phase-specific constraints

## Verification vs validation

- **Verification:** does the package meet its specified contract, requirements, and interfaces?
- **Validation:** does the package contribute to the actual DICE mission need/operational concept in the intended simulation context?
- Prefer acceptance tests that can be checked objectively; state what cannot be tested yet.

## Package brief checklist

- [ ] Anchored to a traceable DICE problem/requirement/metric
- [ ] Single cohesive responsibility; explicit non-goals
- [ ] Owned design decisions hidden behind stable interface
- [ ] Interfaces/contracts and invariants stated
- [ ] Dependencies and external assumptions stated
- [ ] Failure modes/adversary assumptions/observability stated
- [ ] Evaluation hooks / acceptance tests identified
- [ ] Independent testability confirmed or coupling explained
- [ ] Open questions and unresolved constraints listed
- [ ] No unrequested implementation choices
