---
title: "01 — P2P / Communication"
layer_id: "01-p2p-communication"
kind: primary
status: active
tags: [dice, stack, layer, p2p, communication]
---

# 01 — P2P / Communication Layer

**Stack position:** bottom communication layer above compute. **Primary DICE anchor:** sparse peer-to-peer interaction, degraded communications, partial observability.

## Purpose

Enable agents to discover peers, maintain sparse communication relationships, exchange coordination/context messages, and keep operating under bandwidth limits, partial connectivity, and degraded/comms-denied conditions.

## Scope and non-goals

- **In scope:** peer discovery/neighbour management, sparse messaging, topology, degraded-link behavior, message budgeting/telemetry.
- **Not in scope:** task planning/consensus logic (`02`), shared state/context semantics (`03`), agent/model execution (`04`), attack detection policy (`06`).
- **Explicit boundary:** DICE's Q&A focuses adversarial attacks on local models and information received, **not** network infrastructure (`Q53`); this layer still must support sparse/degraded links.

## DICE mapping

| DICE requirement / concept | Source evidence | Role in this layer |
|---|---|---|
| Sparse communication model: agents do **not** communicate with everyone | Q72; §03/§07 transcript | Primary |
| Partial observability; agents not aware of full collective state | Q73; §03 slide 5; §07 slide 9; transcript `03:54–04:28`, `17:27–17:55` | Primary (with `03`) |
| Bandwidth limits prevent a single shared world model; no shared truth | §03 slide 5; transcript `03:54–04:28` | Primary constraint on communication design |
| Unreliable, comms-limited, or comms-denied environments in scope | Q97 | Primary |
| Broken Link / connection breakdowns / agent drop-offs | §03 slide 5; transcript `04:43–05:16` | Primary failure condition (resilience handling in `06`) |
| Only peer-to-peer interaction for TA1 distributed planning | §08 slide 10 | Supporting substrate for `02` |
| Interaction/communication complexity scaling: O(N²) → O(N log N) → O(N); spanning-tree discovery expected route to O(N log N) | §14 transcript `36:26–37:29`; §15 | Primary scaling requirement; `00` capacity, `02` protocol logic |
| Shared plan/context exchanged between agents | §03 slide 5; §07 slide 9 | Supporting transport for `03` |
| Adversarial focus: local models/information, not underlying network infrastructure | Q53 | Scope boundary/assumption |
| Supported communication modalities (e.g., text/vision) described in proposals | Q39 | Primary scope/assumption |
| Message size, encoded-data robustness, channel occupancy matter | Q87 | Primary design parameter (boilerplate-leaning answer: describe assumptions) |
| Agent architecture and inter-agent communication constraints are not directly coupled; both use-case determined | Q76 | Primary boundary assumption (with `04`) |
| Sparse interaction can be pathological: 84.6% single-agent submolts, 0.5% depth ≥2 in MoltNet | §06 slide 8; transcript `13:11–14:21` | Supporting evaluation insight (with `07`) |

## Interfaces and dependencies

- **Below:** compute/runtime capacity and transport substrate (`00`).
- **Above:** messages/topics for coordination (`02`), shared plan/context sync (`03`), agent conversations (`04`), evaluation telemetry/injection (`07`).
- **Cross-layer:** degraded-link and attack/failure context to `06`; topology/messaging metrics to `09`.
- **Open tension:** hybrid locally-centralized/globally-decentralized designs (`Q37`) received only generic Q&A boilerplate; not resolved as accepted or rejected. TA1 still states "only peer-to-peer interaction" (`§08`).

## Candidate package/feature types

- Peer discovery and neighbour management
- Sparse messaging/scheduling protocol
- Message/bandwidth budget and backpressure package
- Topology representation and sparse-topology conformance harness
- Degraded/link-failure event reporting
- Comms scaling benchmark/diagnostics

## Open questions / validation

- What exact sparsity/latency/bandwidth model defines the operational envelope?
- How is interaction count/density measured and constrained?
- How are broken links detected/reported to coordination and resilience layers?
- Are any local-centralized coordination overlays permitted despite TA1 wording? (unresolved `Q37/Q38`)
- What topology/message semantics are required for shared plan/context updates?

## Related DICE sections

- §03 future conflicts/properties/failure model; §07 decentralized self-organization; §08 TA1; §14 metrics; §15 schedule; Q&A: Q53, Q72, Q73, Q97, Q37/Q38 (open).

**DICE source links:** [§03 — Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives](<../../../dice-vault/DICE/03 Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives/Future Conflicts Unfolding at Machine Speed Will Need Autonomous AI Collectives.md>) · [§06 — Controlled Emergence is Key to Mission-Aligned Scalable AI Collective](<../../../dice-vault/DICE/06 Controlled Emergence is Key to Mission-Aligned Scalable AI Collective/Controlled Emergence is Key to Mission-Aligned Scalable AI Collective.md>) · [§07 — Decentralized Self-Organization and Local Control in AI Collectives](<../../../dice-vault/DICE/07 Decentralized Self-Organization and Local Control in AI Collectives/Decentralized Self-Organization and Local Control in AI Collectives.md>) · [§08 — TA1 - Self-Organization for Distributed Planning and Execution](<../../../dice-vault/DICE/08 TA1 - Self-Organization for Distributed Planning and Execution/TA1 - Self-Organization for Distributed Planning and Execution.md>) · [§14 — Notional Program Metrics](<../../../dice-vault/DICE/14 Notional Program Metrics/Notional Program Metrics.md>) · [§15 — Program Schedule](<../../../dice-vault/DICE/15 Program Schedule/Program Schedule.md>) · [Q&A Clarifications](<../../../dice-vault/DICE/Q&A Clarifications.md>)
