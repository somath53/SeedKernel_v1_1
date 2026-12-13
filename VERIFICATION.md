# VERIFICATION.md — TLC Verification Receipt (Release: 12/21/2026)

**Status:** `ACTUAL` (Exhaustive + liveness TLC verification completed on **2026-12-13** with `0` errors; staged for **2026-12-21** public release.)

---

## 1. Bounded-Horizon Statement

Exhaustiveness here is bounded: the exhaustive run covers all reachable states within `MaxCycles = 2`, `MAX_RETRIES = 2`, `|HumanNodes| = 1`, `|MachineNodes| = 2`, `|TraceIds| = |RunIds| = |TestimonyIds| = 1`, `|ExtCauses| = 1`, and `YieldGated = FALSE`. It does not establish behavior for larger node sets, more cycles, or additional trace/run IDs. `RuleE4_CycleMonotonic` is verified up to the cycle horizon, not as an unbounded invariant.

---

## 2. Command Executed (2026-12-13)

**Executed on macOS 15.2 (Intel x86_64, 8 cores, Eclipse Adoptium 21.0.9):**
```bash
java -XX:+UseParallelGC -Xmx4G -jar /tmp/tla2tools.jar -workers auto -lncheck final -cleanup -metadir /tmp/tlc_states -config SeedKernel_v1_1.cfg SeedKernel_v1_1.tla
```

*(Note: `-Xmx4G` was used to fit the 8 GB macOS host; on systems with 16 GB+ RAM, `-Xmx8G` can be used with identical verification semantics.)*

---

## 3. Configured Invariants & Properties

**Unconditional Safety Invariants (`Spec`):**
* `TypeOK`
* `A31_YokedPreserved`
* `A32_EnteredNeverPrimaryState` *(structural atomicity — see `README.md`)*
* `I31_SeatedBranchExclusive`
* `RuleE4_CycleMonotonic`
* `A36_RetryBoundRespected`
* `P2_7_NoUnverifiedMachineTurn` *(safety half only — see `README.md`)*
* `P1_8_RecognizedRunInvariant`

**Temporal & Liveness Properties (`FairSpec` — conditional on weak fairness of `ReconcilePorch`):**
* `I29_Prop`
* `I30_Prop`
* `I33_Prop`
* `P2_4_Prop` *(delivery only; write-only queue)*
* `P2_8_Prop`
* `PorchCauseEventuallyClears` *(unconditional reconciler — see `README.md`)*

---

## 4. Verified SHA-256 File Manifest (`SeedKernel_v1_1_2026-12-21_FINAL.zip`)

| File | SHA-256 |
| :--- | :--- |
| `SeedKernel_v1_1.tla` | `6ee01041c245f85ae72f51ccb4ac4a33290522f1d8148ed7fa12d45df847e9ad` |
| `SeedKernel_v1_1.cfg` | `f023f0973744d431ee67d223809d67e84a2873a43b9ade43292b17d751fe3eef` |
| `README.md` | `b8dd5bca5467471adef9ca408fcf7de24782b3814137828862810c86186a69f0` |
| `LICENSE` | `3f37230e49680cfec0098512b4f769a14ec4a56fa3f0aa2b1230634b562463a0` |
| `tlc_output_2026-12-13.txt` | `18187d99f97ceff40829b13a362a8ee88c961b31e4c5245b6f9d2f376cc8f209` |

*(Note: `SeedKernel_v1_1.tla` and `SeedKernel_v1_1.cfg` use the TLA+ model value `EmptySlot` in place of the string `"EMPTY"` sentinel to avoid heterogeneous string-vs-record equality errors in TLC fingerprinting; no transitions, invariants, liveness properties, or bounds were altered. See `HASHES_2026-12-21.txt` for the complete manifest including `VERIFICATION.md`.)*

---

## 5. TLC Terminal Output (Executed 2026-12-13)

* **Timestamp (Local / UTC):** `2026-12-13 13:05:59 – 13:43:44 PST` (`2026-12-13 21:05:59 – 21:43:44 UTC`)
* **TLC Version / Runtime:** `TLC2 Version 2.19 of 08 August 2024 (rev: 5a47802)` — Eclipse Adoptium 21.0.9 x86_64, Mac OS X 15.2 x86_64, 8 workers, `MSBDiskFPSet`, `DiskStateQueue`
* **Exhaustive Run Result:** `14,376,033` states generated | `2,275,992` distinct states found | `0` states left on queue | Depth `39` | `15` temporal property branches checked (`08min 29s`) | **`0` errors** (`37min 46s` total)

```text
TLC2 Version 2.19 of 08 August 2024 (rev: 5a47802)
Running breadth-first search Model-Checking with fp 114 and seed -613762243228620959 with 8 workers on 8 cores with 3641MB heap and 64MB offheap memory [pid: 2210] (Mac OS X 15.2 x86_64, Eclipse Adoptium 21.0.9 x86_64, MSBDiskFPSet, DiskStateQueue).
Parsing file /Users/sipolchor/Desktop/TLC_RUN_12-13/SeedKernel_v1_1.tla
Parsing file /private/var/folders/5g/bc68gyd9787chpf_0w040t780000gn/T/Naturals.tla
Parsing file /private/var/folders/5g/bc68gyd9787chpf_0w040t780000gn/T/Sequences.tla
Parsing file /private/var/folders/5g/bc68gyd9787chpf_0w040t780000gn/T/FiniteSets.tla
Semantic processing of module Naturals
Semantic processing of module Sequences
Semantic processing of module FiniteSets
Semantic processing of module SeedKernel_v1_1
Starting... (2026-12-13 13:05:59)
Implied-temporal checking--satisfiability problem has 15 branches.
Computing initial states...
Finished computing initial states: 1 distinct state generated at 2026-12-13 13:06:04.
Progress(11) at 2026-12-13 13:06:07: 22,169 states generated (22,169 s/min), 5,339 distinct states found (5,339 ds/min), 2,140 states left on queue.
Progress(19) at 2026-12-13 13:07:07: 751,693 states generated (729,524 s/min), 159,891 distinct states found (154,552 ds/min), 47,181 states left on queue.
Progress(21) at 2026-12-13 13:08:07: 1,334,540 states generated (582,847 s/min), 274,911 distinct states found (115,020 ds/min), 74,419 states left on queue.
Progress(22) at 2026-12-13 13:09:07: 1,884,691 states generated (550,151 s/min), 381,574 distinct states found (106,663 ds/min), 98,061 states left on queue.
Progress(23) at 2026-12-13 13:10:07: 2,415,943 states generated (531,252 s/min), 480,063 distinct states found (98,489 ds/min), 115,919 states left on queue.
Progress(24) at 2026-12-13 13:11:07: 2,935,185 states generated (519,242 s/min), 576,982 distinct states found (96,919 ds/min), 133,333 states left on queue.
Progress(24) at 2026-12-13 13:12:07: 3,472,188 states generated (537,003 s/min), 674,506 distinct states found (97,524 ds/min), 149,532 states left on queue.
Progress(25) at 2026-12-13 13:13:07: 4,005,514 states generated (533,326 s/min), 768,522 distinct states found (94,016 ds/min), 162,961 states left on queue.
Progress(25) at 2026-12-13 13:14:07: 4,519,453 states generated (513,939 s/min), 859,287 distinct states found (90,765 ds/min), 174,414 states left on queue.
Progress(26) at 2026-12-13 13:15:07: 5,059,075 states generated (539,622 s/min), 953,261 distinct states found (93,974 ds/min), 187,443 states left on queue.
Progress(26) at 2026-12-13 13:16:07: 5,578,661 states generated (519,586 s/min), 1,041,400 distinct states found (88,139 ds/min), 197,046 states left on queue.
Progress(27) at 2026-12-13 13:17:07: 6,081,435 states generated (502,774 s/min), 1,128,200 distinct states found (86,800 ds/min), 206,827 states left on queue.
Progress(27) at 2026-12-13 13:18:07: 6,608,379 states generated (526,944 s/min), 1,215,185 distinct states found (86,985 ds/min), 215,949 states left on queue.
Progress(28) at 2026-12-13 13:19:07: 7,088,448 states generated (480,069 s/min), 1,293,054 distinct states found (77,869 ds/min), 217,465 states left on queue.
Progress(28) at 2026-12-13 13:20:07: 7,598,067 states generated (509,619 s/min), 1,375,899 distinct states found (82,845 ds/min), 223,993 states left on queue.
Progress(28) at 2026-12-13 13:21:07: 8,093,377 states generated (495,310 s/min), 1,454,903 distinct states found (79,004 ds/min), 229,142 states left on queue.
Progress(29) at 2026-12-13 13:22:07: 8,548,185 states generated (454,808 s/min), 1,525,122 distinct states found (70,219 ds/min), 226,189 states left on queue.
Progress(29) at 2026-12-13 13:23:07: 8,987,414 states generated (439,229 s/min), 1,591,990 distinct states found (66,868 ds/min), 227,278 states left on queue.
Progress(29) at 2026-12-13 13:24:07: 9,480,411 states generated (492,997 s/min), 1,666,022 distinct states found (74,032 ds/min), 225,534 states left on queue.
Progress(30) at 2026-12-13 13:25:07: 9,938,702 states generated (458,291 s/min), 1,733,001 distinct states found (66,979 ds/min), 217,504 states left on queue.
Progress(30) at 2026-12-13 13:26:07: 10,420,415 states generated (481,713 s/min), 1,801,592 distinct states found (68,591 ds/min), 211,679 states left on queue.
Progress(30) at 2026-12-13 13:27:07: 10,894,987 states generated (474,572 s/min), 1,868,564 distinct states found (66,972 ds/min), 203,931 states left on queue.
Progress(31) at 2026-12-13 13:28:07: 11,352,566 states generated (457,579 s/min), 1,930,433 distinct states found (61,869 ds/min), 188,861 states left on queue.
Progress(31) at 2026-12-13 13:29:07: 11,833,264 states generated (480,698 s/min), 1,992,792 distinct states found (62,359 ds/min), 172,415 states left on queue.
Progress(31) at 2026-12-13 13:30:07: 12,296,928 states generated (463,664 s/min), 2,053,171 distinct states found (60,379 ds/min), 155,572 states left on queue.
Progress(32) at 2026-12-13 13:31:07: 12,733,507 states generated (436,579 s/min), 2,105,335 distinct states found (52,164 ds/min), 131,225 states left on queue.
Progress(32) at 2026-12-13 13:32:07: 13,177,945 states generated (444,438 s/min), 2,158,206 distinct states found (52,871 ds/min), 106,760 states left on queue.
Progress(33) at 2026-12-13 13:33:07: 13,588,341 states generated (410,396 s/min), 2,201,323 distinct states found (43,117 ds/min), 75,098 states left on queue.
Progress(34) at 2026-12-13 13:34:07: 13,991,267 states generated (402,926 s/min), 2,242,781 distinct states found (41,458 ds/min), 41,896 states left on queue.
Progress(37) at 2026-12-13 13:35:07: 14,346,193 states generated (354,926 s/min), 2,274,521 distinct states found (31,740 ds/min), 4,894 states left on queue.
Progress(39) at 2026-12-13 13:35:13: 14,376,033 states generated, 2,275,992 distinct states found, 0 states left on queue.
Checking 15 branches of temporal properties for the complete state space with 34139880 total distinct states at (2026-12-13 13:35:13)
Finished checking temporal properties in 08min 29s at 2026-12-13 13:43:43
Model checking completed. No error has been found.
  Estimates of the probability that TLC did not check all reachable states
  because two distinct states had the same fingerprint:
  calculated (optimistic):  val = 1.5E-6
  based on the actual fingerprints:  val = 4.8E-6
14376033 states generated, 2275992 distinct states found, 0 states left on queue.
The depth of the complete state graph search is 39.
The average outdegree of the complete state graph is 1 (minimum is 0, the maximum 10 and the 95th percentile is 4).
Finished in 37min 46s at (2026-12-13 13:43:44)
```

> **Scope Statement:** This receipt establishes `ACTUAL` status for the checked properties within the modeled bounds only; it does not establish empirical claims, production correctness, or the Kernel's conditional authorized-reconciler liveness (see `README.md`).
