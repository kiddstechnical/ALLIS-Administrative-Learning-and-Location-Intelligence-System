<div align="center">

# ALLIS — Relational Geometry Plan

### A proposed test of connections and meaning

<br>

![Status](https://img.shields.io/badge/STATUS-PLAN_ONLY-f59e0b?style=for-the-badge)
![Data](https://img.shields.io/badge/DATA-NOT_SELECTED-64748b?style=for-the-badge)
![Execution](https://img.shields.io/badge/EXECUTION-NOT_AUTHORIZED-64748b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔬 Purpose

This plan tests whether an answer depends on the right connection between facts. It keeps the facts in place and changes only selected links. The method separates having information from having it properly arranged. The plan does not permit anyone to run the test.

The main hypothesis predicts a focused effect. Changing a needed link should hurt performance more than changing an unrelated one. The opposing hypothesis predicts little difference. Both outcomes would be useful.

```math
H_1:\; \Delta_{needed} > \Delta_{unrelated}, \qquad H_0:\; \Delta_{needed} \approx \Delta_{unrelated}
```

---

# 🗂️ The data

Good test data contains several separate relationships. A gauge record, for example, may link to a point, a county, a river, a source, and a time. Independent public records should confirm each link. Names must not give away the answer, as a hospital named after its city would.

No data set has been selected. Candidates include geographic names, bridges, stream gauges, waterways, and historic places. Every candidate needs a source, a permitted use, a file list, and a fingerprint. Selection comes before the method is fixed.

| Relationship | Question |
|---|---|
| Entity to place | Where is it? |
| Entity to feature | Which river, road, or district does it belong to? |
| Observation to subject | What does it describe? |
| Record to time | When does it apply? |
| Record to source | Who supports it? |

---

# ⚖️ Three matched versions

Each record appears in three versions. The first keeps every link correct. The second changes a link outside the question, and the third changes the link needed to answer. Matching the versions lets each record serve as its own comparison.

Other conditions stay the same. The names, number of links, question, model, and settings do not change. A shuffle uses a recorded seed so others can repeat it. A machine check confirms only the planned link has moved.

```math
\Delta_i^{R} = Y_i^{C} - Y_i^{R}, \qquad \Delta_i^{I} = Y_i^{C} - Y_i^{I}
```

| Symbol | Meaning |
|---|---|
| $`C`$ | Correct version |
| $`I`$ | Unrelated change |
| $`R`$ | Needed link changed |
| $`Y`$ | Score |

---

# 📏 Judging the answers

A strong answer says no more than the evidence allows. It may name the right place, state uncertainty, or say the information is incomplete. An honest "cannot tell" can be the best answer. Unsupported detail counts as an error even when it sounds confident.

The plan keeps two truths apart. One is the real relationship in the world. The other is the relationship supplied in the test. A system may follow the supplied link, notice the conflict, or rely on outside knowledge, and each response receives its own label.

| Measure | Definition |
|---|---|
| Accuracy | Supported correct answers ÷ eligible tasks |
| Unsupported detail | Unsupported specific claims ÷ eligible answers |
| Suitable uncertainty | Correct uncertain answers ÷ unclear trials |
| Link following | Answers matching the supplied link ÷ changed-link trials |

---

# 🔁 Restoration and focused effects

A stronger test changes a link and then restores it. The answer should change and then return. Other abilities should stay fairly steady. This pattern would point to the link rather than a general disturbance.

Tests can also compare kinds of links. A changed place should affect a place question more than a time question. A changed date should do the reverse. A pattern running along the diagonal of the results table would support a focused effect.

---

# 🔒 Conditions before a run

Several choices must be fixed before any test begins. They include the questions, data, sample size, scoring, model version, and statistical method. Reviewers should not know which version they are scoring. Any later change needs a written amendment.

Matched records call for a paired analysis. Possible methods include paired proportions, mixed-effects models, bootstrap intervals, and permutation tests. The report should show the size and uncertainty of an effect along with any significance test. Mixed and negative results stay in the record.

| Gate | Status |
|---|---|
| Data selected and checked | No |
| Method and scoring fixed | No |
| Program and model identified | No |
| Execution approved | No |
| Results | None |

---

# ⛔ What would weaken the idea

The hypothesis weakens if a needed link has no repeatable effect. It also weakens if unrelated changes do equal harm. Results explained by wording, length, or one fragile prompt would not support it. Failure to recover after restoration would raise further doubt.

A favorable result would remain narrow. It would show one relationship matters for one system, data set, and task. It would not prove all meaning or intelligence depends on geometry. A wider claim would need wider tests.

[Relational geometry](../README.md) · [Research foundations](../../README.md)

---

[ALLIS home](../../../README.md) · [Current state](../../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/research/relational-geometry/protocols/referential-geometry-plan.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
