<div align="center">

# ALLIS — R1 Theorem Registry

### Rules for approving and applying a change

<br>

![Propositions](https://img.shields.io/badge/PROPOSITIONS-12-7c3aed?style=for-the-badge)
![Proven](https://img.shields.io/badge/PROVEN-11-22c55e?style=for-the-badge)
![Disproven](https://img.shields.io/badge/DISPROVEN-1-f59e0b?style=for-the-badge)
![Dgm](https://img.shields.io/badge/DGM-HALTED-64748b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔐 The question

Can a proposed change approve itself? The R1 family says no within its model. The model follows a change through approval, a work area, and a final receipt. It covers eleven source files from the DGM Step 12 path.

Twelve statements receive a decision. Eleven are proven, and one is shown to be false. The results describe the model and not the whole of ALLIS. DGM is halted in the running release, so the registry serves study and design.

---

# ✅ Principal results in Lean

Four principal results carry the main story. The first lists everything a successful change must have. The next two show what happens with a bad approval and with an empty work area. The last one shows a hoped-for rule to be false.

Matching evidence differs among them. Separate records match T12D-B and T12D-C with live observations. No one has watched T12D-A succeed in real operation, so its label stays at machine-checked. The labels should not be blended.

| Result | Plain meaning | Status |
|---|---|---|
| [`T12D-A`](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/AuthorizedAdoption/T12DA.lean) | A successful change has approval, a safe target, the expected starting point, a fresh one-time permission, and a receipt | `MACHINE_CHECKED` |
| [`T12D-B`](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/AuthorizedAdoption/T12DB.lean) | An invalid approval leads to no publication | `CORRESPONDENCE_VERIFIED` |
| [`T12D-C`](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/AuthorizedAdoption/T12DC.lean) | An empty work area leads to no claim and no change | `CORRESPONDENCE_VERIFIED` |
| [`P12C-09`](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/AuthorizedAdoption/P12C09.lean) | "Every claimed task reaches a final state" | `MACHINE_CHECKED_DISPROVEN` |

```math
M_{auth} \Rightarrow V_{auth} \land V_{target} \land V_{pre} \land V_{once} \land S_{spent} \land R_{receipt}
```

---

# 🧱 Supporting lemmas

A lemma is a smaller result used along the way. The eight lemmas below come from the Step 12 source study. Each one names something a successful step guarantees. None of them grants permission to act.

The lemmas use machine-run source checks rather than Lean. The four principal results above have their own Lean proofs. Both kinds of evidence have value, but they are not equal. The table keeps the original numbers for readers who need to trace them.

| Number | Lemma | Status |
|---|---|---|
| A.33 | Publication happens only after validation | Proven in the source model |
| A.34 | Validation includes approval and an allowed target | Proven in the source model |
| A.35 | A successful change has a valid approval | Proven in the source model |
| A.36 | A successful change has a safe target | Proven in the source model |
| A.37 | A successful change begins from the expected condition | Proven in the source model |
| A.38 | A successful change uses a fresh one-time approval | Proven in the source model |
| A.39 | A successful change marks the approval as spent | Proven in the source model |
| A.40 | A successful change has a matching receipt | Proven in the source model |

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Step 12 source commit | `20c8cbe175781c8a1c05d65c03977859ceca884a` |
| Step 12 final seal | `b00a954a924d3aa3490a5bcb8d4473da2b6885b8c41e116cf03545fee975c23b` |
| Lean R1 proof commit | `71ee78982c918145ca73850170a4c2a8a447170d` |

[Formal model](formal-model.md) · [Counterexample](counterexample-registry.md) · [R1 record](lean/workstream-closeout-r1.md) · [Model to source](../../correspondence/authorized-adoption/model-to-source.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/formal-verification/authorized-adoption/theorem-registry.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
