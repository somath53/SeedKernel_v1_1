# Auditor Note: `Transduce(n)` and `Open_Unmet`

- **Date:** 2026-12-13
- **Applies To:** `SeedKernel_v1_1.tla` / `SeedKernel_v1_1.cfg`
- **Record Type:** Verification Addendum (No specification modification required; the frozen baseline release files in the repository, including `README.md`, and `HASHES_2026-12-21.txt` remain unchanged)

---

## 1. Audit Question

In `SeedKernel_v1_1.tla`, `Transduce(n)` permits a node to transition from either `Embraced` or `Open`, without gating on whether `UnsealTestimony` resolved to `Open_Met` or `Open_Unmet`. Does permitting transduction after `Open_Unmet` represent a fidelity gap between the formal model and the intended architecture?

## 2. Determination

**No. This behavior is intentional.**

**Core Principle:** *Epistemic recording is not punitive gating.*

`SeedKernel_v1_1` deliberately separates **epistemic judgment** (recording what an examination established) from **operational enforcement** (deciding what the system is permitted to do next).

| Condition | Architectural Function | Consequence |
| :--- | :--- | :--- |
| **`Open_Unmet`** | Epistemic finding — records that a criterion was not met | Preserved; does not automatically deadlock or exile the node |
| **Operational safety fault** | Protective containment through `OpPorchHold` | Forward progression is held pending recovery |
| **Occupied destination slot** | Pre-state empty-slot guard (`= EmptySlot`) | The conflicting transition is not enabled |
| **Policy-layer gate** | Domain-specific operational enforcement | Downstream applications may read `Open_Unmet` and block progression as required |

## 3. Architectural Rationale (Seed Grammar)

1. **Epistemic Accountability Without Coercion:** If an unmet finding automatically triggered a hard lock, nodes would face a perverse incentive to suppress or manufacture `Open_Met` to preserve movement. Separating recording from punishment ensures truthful reporting never costs a participant its continuity.
2. **Safety Faults, Slot Guards & Unmet Findings:** Operational safety faults escalate into `OpPorchHold` (`A36_RetryBoundRespected`) with forward progression blocked by transition guards (`~PorchBlocked`), while occupied destination slots are protected by pre-state empty-slot guards (`= EmptySlot`) so conflicting transitions are not enabled. An `Open_Unmet` outcome is an honest finding, not a safety fault.
3. **Liveness & Governed Recurrence:** Hard-blocking `Transduce(n)` on `Open_Unmet` could strand a node in `Open` unless an alternative resolution or progression path were provided. If progression instead depended on satisfying a prescribed compliance condition, that design could introduce coercive pressure. The v1.1 architecture avoids making an unmet epistemic finding an automatic operational lock, preserving the distinction between truthful recording and downstream enforcement.
4. **Minimal Kernel, Composable Policy:** The Kernel is designed to preserve non-coercion, truthful memory, and protective containment. Strict domain-level blocking belongs at the policy layer, where downstream deployments can gate on the recorded `Open_Unmet` status.

## 4. Formal Verification Boundary (`I29_Prop` & `I33_Prop`)

To maintain strict precision between architectural intent, specification rules, and machine-checked properties in v1.1:

- **Encoded in the specification and checked within the TLC run (v1.1):** `Transduce(n)` does not block on `Open_Unmet`; invariant `A36_RetryBoundRespected` verifies that retry exhaustion raises `OpPorchHold`, while transition guards (`~PorchBlocked`) enforce containment during holds (dedicated containment invariants are deferred to v1.2); pre-state slot collisions are guarded by empty-slot preconditions (`= EmptySlot`); temporal property `I29_Prop` (`[][I29_NonDestructiveHistory]_vars`) enforces non-shrinking monotonicity over `milestones` and `inbound_signals`, plus preservation of occupied `lattice` and `committed_runs` entries; and temporal property `I33_Prop` (`[][I33_UnmetCriterionPreserved]_vars`) guarantees that once an artifact's status is recorded as `Open_Unmet`, no subsequent transition can overwrite that status.
- **Explicit boundary:** `I29_Prop` itself does not cover the mutable artifact status map—immutability of `Open_Unmet` is enforced separately by `I33_Prop`. Likewise, `A36_RetryBoundRespected` verifies `OpPorchHold` escalation rather than asserting containment as a standalone invariant.
