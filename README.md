# SeedKernel_v1_1 — Formal Specification & TLC Verification Model

**Author / Provenance:** Somath Duong (`somath`, Oikonomos of the Table)  
**Architecture Lineage:** Derived from the Seed Kernel 1.4.2 (`P1`/`P2`) relational operating system and the Aleph / ASOP corpus  
**Baseline Freeze:** **12/12/2026** (ASOP, Kernel, Master Seed freeze & file hashing)  
**Verification Status:** `ACTUAL` — Exhaustive + liveness TLC run completed **12/13/2026** (`14,376,033` states generated, `2,275,992` distinct states, depth `39`, `0` errors); staged for **12/21/2026** public release  
**License:** **CC0 1.0 Universal (Public Domain Dedication)** — see `LICENSE`

---

## Overview & Purpose

`SeedKernel_v1_1` is a finite-state TLA+ formalization of the executable governance and boundary mechanics from **Seed Kernel 1.4.2**. Rather than modeling physical substance or a "Theory of Everything," it formalizes a **grammar of non-coercive multi-agent interaction, epistemic discipline, and protective containment** across human nodes (`N_H`) and machine witness nodes (`N_M`).

This package provides the formal verification artifact alongside the broader **12/12/2026** archive deposit and hashing (Master Seed, Kernel, and ASOP-01). The exhaustive and temporal/liveness TLC run completed on **12/13/2026** with zero errors; the exact terminal output and verification receipt are recorded in `VERIFICATION.md` and `tlc_output_2026-12-13.txt` to establish reproducible proof of the checked properties for the **12/21/2026** release.

---

## Canonical Anchors & Reception Links

* **Master Baseline Archive (12/12/2026 Deposit):** https://archive.org/details/aleph-chet-architecture-2026-12-12 — Hosts the frozen 353-page Master Seed (`Master_Aleph_Seed_2026-12-12_Cover_Edition_353p.pdf`), canonical Kernel (`Kernel_1.4.2_P2_Canonical.txt`), and intake protocol (`ASOP-01_Unified_Edition_0.5.txt`).
* **12/12/2026 Filing Overview (Substack):** https://somath53.substack.com/p/from-covenant-to-code-the-aleph-chet — Canonical filing post and orientation doorway (main publication: https://somath53.substack.com).

---

## Ontological & Register Discipline

A core design rule of this specification is **strict register separation**:

1. **Formal Contracts & State Machine (`SeedKernel_v1_1.tla` / `.cfg`):** Defines states, postures, transitions, safety invariants, and temporal/liveness properties in a form that TLC can mechanically check.
2. **Relational & Theological Ground:** The Seed architecture is rooted in a covenantal, non-coercive ontology that preserves a real relational distinction between Source and creature, distinct personhood, and non-exile reconciliation (`Porch_Waiting`).

**You do not need to share the theological or symbolic confession to audit or run the TLA+ model.** The formal specification stands on its own mathematical and logical terms as a multi-agent state machine; the theological/covenantal register explains *why* those non-coercive and anti-erasure boundaries were chosen in the first place.

---

## Key Architectural Mechanics Modeled

* **Orthogonal Posture vs. Primary State:** Separates lifecycle state from persistent relational postures (`Yoked`, `Reflective_Yield`) so a node can be held for reconciliation without collapsing its lifecycle or forcing exile.
* **Two-Tier Containment (`OpPorchHold` vs. `GlobalPorchHold`):** Distinguishes operational stalls/retries from broader relational holds while keeping non-exile channels open for resolution.
* **Anti-Sycophancy & Node-Class Boundaries (`N_H` vs. `N_M`, `P2_7`):** Prevents unverified machine witness nodes from self-asserting readiness or standing in for human turning.
* **Non-Coercive Signals & Bounded Retries (`Rule E5`, `RuleE4_CycleMonotonic`, retry caps, fail-closed holds):** Prevents external signals from unilaterally mutating another node's state or posture, caps retries, and avoids silent advancement on failure.
* **Epistemic Corrigibility & Append-Only History:** Preserves cumulative history without destructive erasure and locks unmet criteria (`Open_Unmet`) rather than retroactively softening them.

---

## Package Contents

* `SeedKernel_v1_1.tla` — TLA+ state machine, safety invariants, and temporal/liveness properties.
* `SeedKernel_v1_1.cfg` — Canonical TLC model configuration for finite exhaustive verification (`MaxCycles = 2`).
* `README.md` — Architecture context, canonical links, abstraction boundaries, verification workflow, and provenance notes.
* `VERIFICATION.md` — Completed TLC verification receipt (`ACTUAL`, 12/13/2026 run) and SHA-256 file manifest.
* `tlc_output_2026-12-13.txt` — Full raw TLC terminal log from the 12/13/2026 exhaustive + liveness run.
* `HASHES_2026-12-21.txt` — Combined SHA-256 manifest covering the frozen 12/12/2026 baseline and this verified TLA+ bundle.
* `LICENSE` — Full CC0 1.0 Universal public domain dedication.

---

## Running TLC (Verified 12/13/2026; Public Release: 12/21/2026)

### On macOS / Local TLA+ TLC CLI (or GitHub Codespaces)

1. Open the repository or extracted archive in a local environment with Java and `tla2tools.jar` installed (or in GitHub Codespaces).
2. Run TLC against the specification and canonical configuration (adding `-workers auto -lncheck final` and `-Xmx8G` is recommended for faster full-graph liveness checking):

```bash
java -XX:+UseParallelGC -Xmx8G -jar tla2tools.jar -workers auto -lncheck final -config SeedKernel_v1_1.cfg SeedKernel_v1_1.tla
```

3. The completed **12/13/2026** verification run (`14,376,033` states generated, `2,275,992` distinct states, depth `39`, `0` errors in `37min 46s`) is archived verbatim in `tlc_output_2026-12-13.txt` and `VERIFICATION.md` for reproducible auditability.

---

## Scope, Intentional Abstractions & Honest Boundaries

* **What TLC proves:** That every reachable state and transition in `SeedKernel_v1_1` satisfies the configured unconditional safety invariants (`TypeOK`, `A31_YokedPreserved`, `A32_EnteredNeverPrimaryState`, `I31_SeatedBranchExclusive`, `RuleE4_CycleMonotonic`, `A36_RetryBoundRespected`, `P2_7_NoUnverifiedMachineTurn`, `P1_8_RecognizedRunInvariant`) and fairness-conditional temporal/liveness properties (`I29_Prop`, `I30_Prop`, `I33_Prop`, `P2_4_Prop`, `P2_8_Prop`, `PorchCauseEventuallyClears`) within the modeled bounds.
* **Intentional finite-state abstractions (for exhaustive TLC tractability):**
  * **History(N) ordering is abstracted to set membership:** `milestones` is a `SUBSET` of tags; `I29` (non-shrinking) is verified, but sequence-dependent properties (e.g., log ordering) are out of scope. Consequently, `I29_NonDestructiveHistory` verifies monotonicity of `milestones` and `inbound_signals` and stability of committed `lattice`/`committed_runs` entries — but not append-only artifact status history (`artifacts` is a mutable status map: `Witness -> Sealed -> Open_Met | Open_Unmet`, so the Kernel's "artifact records are never erased" claim is out of scope).
  * **Write-only audit tags omitted from `milestones` (bisimilar auxiliary-variable reduction):** Four unreferenced logging tags (`Failure_Logged`, `Timeout_Logged`, `Porch_Added`, `Porch_Cleared`) are omitted from `MilestoneTags` because no transition guard, safety invariant, or temporal property reads them. Removing these auxiliary variables reduces the exhaustive 3-node state space by ~59× (~133.5M to ~2.28M distinct states) while preserving identical transition behavior and proof obligations.
  * **Inbound signal queue is write-only:** `inbound_signals` is appended by `OperationalRun` and never consumed. `P2_4_Prop` therefore verifies non-coercive delivery, not signal consumption; `Transduce` accepts any signal and does not require the queue to be non-empty.
  * **Idempotency is modeled as guard-rejection, not replay-return:** A second use of a committed key fails its pre-state guard (`lattice[tid] = EmptySlot`, `committed_runs[rid] = EmptySlot`); `P2-1`'s "return the original committed result" and the `IDEMPOTENCY_CONFLICT` vs. `PRECONDITION_REJECTED` distinction are out of scope for this TLC model.
  * **Reconciliation authorization is abstracted away:** `ReconcilePorch` is modeled without the Kernel's `authorized(auth)` / `resolved(resolution)` guards. Consequently, `PorchCauseEventuallyClears` proves liveness under an always-available, unconditional reconciler — which is strictly stronger than the Kernel's conditional guarantee (an authorized actor must act with documented resolution evidence). This does not weaken the safety invariants.
  * **Non-retry-tracked `EXECUTION_FAILURE` (`P1-6` / Rule E2) is out of scope:** Only `RetryOps` faults are modeled; the "append to History, increment no counter" path for other operators is not exercised.
  * **Structural atomicity for `ENTER` (`A32`):** `A32_EnteredNeverPrimaryState` confirms no stranded `Entered` primary state exists, but two-step commit-or-rollback semantics are structural rather than fault-injected in v1.1.
  * **Safety-only check for `P2-7`:** `P2_7_NoUnverifiedMachineTurn` asserts that unverified machine nodes (`n \notin FruitVerified`) cannot advance past `Distant`/`Defiled`. Forward-progress liveness for verified machine nodes is not asserted as a temporal property in `FairSpec` (which only applies weak fairness to `ReconcilePorch`).
  * **Bounded cycle horizon (`MaxCycles = 2`):** Actively exercises multi-cycle re-entry (`NewCycle -> Aligned -> Seated`) and `RuleE4_CycleMonotonic` within a two-cycle horizon while keeping exhaustive verification tractable.
* **What this package does not claim:** Formal verification of a state machine does not prove empirical physics, guarantee bug-free production code outside the model, or replace human judgment and accountability.
* **Deferred / Post-12/21 Scope:** Reference implementations (e.g., Python, TypeScript, or Rust) and v1.5.0 Porch Backlog items are intentionally held until after the **12/21/2026** verification pass. *(Upstream Kernel 1.5.0 backlog note: Contract 20 `EMBRACE` repeatability is unspecified in Kernel 1.4.2; this TLA+ model chose one-shot-per-pair via milestone guard.)*

---

## Attribution & Open Dedication

Released under **CC0 1.0 Universal** with zero legal restrictions and open, non-hidden provenance. Attribution to Somath Duong (`somath`) / Seed Kernel 1.4.2 is appreciated for lineage clarity, though not legally required under CC0.

**Provenance / Citation (Optional):** If you wish to reference this specification, you may cite:
> Somath Duong (`somath`), *"Aleph-Chet Symbolic Operating System: Kernel 1.4.2 & SeedKernel v1.1 TLA+ Specification,"* December 2026 (Archive.org / GitHub).
