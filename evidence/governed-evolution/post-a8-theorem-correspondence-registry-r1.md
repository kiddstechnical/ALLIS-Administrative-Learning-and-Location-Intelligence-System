<div align="center">

# ALLIS — Theorem Match Registry

### Which DGM rules match observed behavior

<br>

![Source Files](https://img.shields.io/badge/SOURCE_FILES-11_OF_11-22c55e?style=for-the-badge)
![Match](https://img.shields.io/badge/MATCH-POINT_IN_TIME-f59e0b?style=for-the-badge)
![Dgm](https://img.shields.io/badge/DGM-HALTED-64748b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔗 What the record shows

This registry separates complete matches, a partial match, and a false rule. T12D-B has a proof, matching code, and a fitting observation. T12D-C has all three as well. T12D-A has a proof and matching code. It lacks an observed success, so it keeps a lower label.

P12C-09 has a counterexample confirmed by Lean. Good behavior on one day cannot make the rule true. Complete, partial, and false results should never share a label.

| Rule | Proof | Code | Observation | Label |
|---|---|---|---|---|
| `T12D-A` | Pass | Match | None | `MACHINE_CHECKED` |
| `T12D-B` | Pass | Match | Bad approval refused | `CORRESPONDENCE_VERIFIED` |
| `T12D-C` | Pass | Match | Empty area unchanged | `CORRESPONDENCE_VERIFIED` |
| `P12C-09` | Counterexample | Match | Not needed | `MACHINE_CHECKED_DISPROVEN` |

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Step 12 source commit | `20c8cbe175781c8a1c05d65c03977859ceca884a` |
| Step 12 source tree | `8d0840f076e84b4033ff398f602fb81a6d6e29f2` |

[R1 theorem registry](../../formal-verification/authorized-adoption/theorem-registry.md) · [DGM match review](../../acceptance/closeout/post-a8-dgm-correspondence-close.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/evidence/governed-evolution/post-a8-theorem-correspondence-registry-r1.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
