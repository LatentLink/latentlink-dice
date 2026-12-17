---
title: "Missing Layers Review"
status: active
tags: [dice, stack, coverage, gaps]
---

# Missing Layers Review

This review asks whether any DICE technical requirement/concept lacks a coherent home in the 10-layer stack. Layer assignment is tracked in detail in [Coverage Matrix](<Coverage Matrix.md>).

## Result

**No missing layer is required for the technical requirements reviewed so far.** On this review pass, the extracted technical requirements, properties, failure conditions, metrics, and Q&A clarifications map either as a primary or supporting responsibility of at least one existing layer. See [Q&A Disposition](<Q&A Disposition.md>) for the full 114-question review and [Coverage Matrix](<Coverage Matrix.md>) for per-item traceability; future BAA clarifications may still justify a new layer (change rule below).

## Borderline concepts reviewed and resolved in existing layers

| Candidate concept | Outcome | Rationale / mapped layer |
|---|---|---|
| Role evolution, role discovery/realignment/refinement, peer-consensus reputation | Mapped into existing layers | Role coherence/refinement is a `05` local-control concern; role assignment/discovery and reputation/mechanism interaction are `02` coordination concerns (§15 schedule; Q93/Q94). No separate layer needed yet. |
| Mechanism/incentive design, auctions, game theory | Mapped into existing layers | Candidate coordination/agreement mechanisms in `02` (§08–§09); not a base-layer requirement. |
| Trust/assurance/security frameworks | Mapped into existing layers | Resilience/adversary/assurance in `06`; mission/assurance governance in `08`; audit/conformance in `09` (Q6, Q13, Q53). |
| Simulation environment ownership and experiment operations | Mapped into existing layers | `07` evaluation/Digital Society owns simulation scenarios/experiments/metrics; `00` supplies compute/scale runtime; `09` supplies reproducibility/telemetry. |
| Program phases, simulation releases, team-vs-team, down-select, award rules | Not a technical stack layer | Program/administrative constraints tracked in the non-stack section of [Coverage Matrix](<Coverage Matrix.md>); technical evaluation gates map to `07` and capability evolution to `00`/`02`/`05`. |
| Human/oversight/authority/mission command | Mapped into existing layer | `08` Mission/Application owns human mission assignment, oversight, DoW use cases, guarantee/assurance framing. |
| **Intra-collective governance, authority boundaries, trust lineage, emergent hierarchy** | **Provisionally mapped — open; no new layer yet** | Q14/Q27/Q29/Q93 (BAA-deferred/boilerplate/background): organizational roles/authority allocation provisionally `02`; trust lineage/revocation/recoverability `06`; human→collective authority boundary `08`. Revisit if BAA defines distinct decentralized-governance requirements (Q27) or organizational-role semantics (Q93). |
| Shared plan/context and evidence/provenance | Mapped into existing layer | `03` State/Context/Memory owns shared plan/context, evidence/provenance, consistency/incompleteness; provenance/audit also flows to `09` and integrity guards to `06`. |
| Generic software tooling/language/runtime choices | Not a DICE-derived layer | DICE sources do not mandate implementation languages or libraries; `00` is a capability layer, not a product choice. |

## Remaining gaps / open questions (not missing layers)

These are unresolved requirements/assumptions to track in problem discovery rather than new layer needs:

- **Hybrid local-centralized coordination** (`Q37`, `Q38`) is only answered with generic Q&A boilerplate; TA1 still states only peer-to-peer interaction (`§08`). If future BAA clarification requires a distinct coordination governance layer, revisit `02`/`08`.
- **Fixed models vs fine-tuning** (`Q95` vs `Q24`/`Q25`) affects `03`/`04`/`05` boundaries; unresolved, not a new layer.
- **Attack model specifics** (Q15/Q53 broad; most details BAA-deferred) remain an open assumption in `06`/`07`.
- **Simulation fidelity and domain semantics** (Physical/Social/Cyber; Q99/Q100–Q102 deferred) remain open in `07`.
- **Notional metric definitions** (MSR, recovery timebase, failure/compromise percentages, mission complexity, emergent teaming/adaptation novelty) remain open across `07`/`09`.
- **Q76** explicitly separates agent architecture from inter-agent communication constraints (use-case determined) — boundary between `04` and `01`/`02` should stay explicit.
- **Q10** broadens local-rule substrates beyond ML policies — `02` must not narrow coordination to ML-only rules.
- **Q14/Q27/Q29/Q93 governance cluster** remains open/BAA-dependent as noted above.

## Change rule

If a future DICE requirement cannot be assigned honestly as primary/supporting to any of the 10 layers, add an entry here with the unmapped requirement/source and a proposed new layer (purpose, boundary, source anchors) before adding it to [Home](Home.md).
