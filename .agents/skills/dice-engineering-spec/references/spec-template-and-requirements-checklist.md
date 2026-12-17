# Engineering Spec Reference

Synthesized from INCOSE Guide to Writing Requirements / ISO/IEC/IEEE 29148, NASA systems engineering verification/validation, and Parnas modularity.

## Requirement statement qualities (INCOSE/ISO 29148-inspired)

- **Necessary:** defines a capability/constraint/quality needed for the source need or mission.
- **Appropriate:** level of detail matches the package/level of abstraction.
- **Unambiguous:** one intended interpretation; define units/conditions.
- **Complete:** enough conditions/constraints/quality to satisfy the need.
- **Singular:** one capability/constraint/quality per requirement.
- **Feasible:** realizable within known constraints/risk.
- **Verifiable:** can be checked by test/analysis/inspection/demonstration.
- **Correct:** accurate transformation from the source/need.
- **Conforming:** uses consistent terminology/pattern.

For sets: complete, consistent (no conflicts/duplicates), feasible, comprehensible, validatable, traceable.

## Statement pattern

`When <condition/trigger>, the <package/entity> shall <observable behavior> <within/under constraint>.`

Attach:
- **Rationale** — why required.
- **Source** — section note, slide, transcript timestamp, Q#.
- **Verification method** — test / analysis / inspection / demonstration.
- **Status** — requirement / assumed / open question / BAA-dependent.

## Verification vs validation

- **Verification:** does the package meet its specified requirements/contracts/interfaces?
- **Validation:** does it help satisfy the DICE mission need in the intended simulation/operational context?
- Both should be addressed; state what cannot yet be validated.

## Spec template checklist

- [ ] Scope, DICE anchor, non-goals, assumptions
- [ ] Operational/ConOps context excerpted from DICE sources
- [ ] Needs vs requirements separated
- [ ] Requirements table with ID, statement, rationale, source, verification method
- [ ] Interfaces/contracts/invariants and dependency assumptions
- [ ] Failure/adversary assumptions and resilience level(s)
- [ ] Metrics/evaluation hooks/acceptance criteria
- [ ] Verification and validation plan
- [ ] Risks/open questions/BAA/notional caveats
- [ ] Traceability back to DICE sources; no unsupported requirements
