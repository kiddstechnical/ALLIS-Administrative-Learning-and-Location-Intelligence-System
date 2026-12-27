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

R1 asks whether a change can approve itself, act without work, or always finish. The model shows a change needs a separate approval. A bad approval never reaches the approved area. An empty work area leads to no change. The worker has nothing to claim.

The promise to finish every claimed task is false. A failed last step leaves the task claimed. Self-approval, empty work, and certain completion all receive a clear answer.

---

# ✅ Principal results in Lean

The principal results differ in proof, observation, and status. T12D-A has a proof but no observed success in real operation. Its status is `MACHINE_CHECKED`. T12D-B and T12D-C have proofs and matching observations. Their status is `CORRESPONDENCE_VERIFIED`.

P12C-09 has a counterexample. Its status is `MACHINE_CHECKED_DISPROVEN`. Proof, observation, and status should be read together for each result.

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

The eight lemmas cover validation, safe conditions, and lasting records. Validation includes an approval and an allowed target. Publication cannot come before it. Safe conditions include the expected starting point and a fresh approval. A changed file or spent approval does not qualify.

Lasting records include the spent mark and the receipt. These lemmas use machine-run source checks, while the four principal results use Lean. Validation, safe conditions, and lasting records support the larger theorem.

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
