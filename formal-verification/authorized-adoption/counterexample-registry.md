<div align="center">

# ALLIS — Counterexample Registry

### A useful result about a rule shown to be false

<br>

![Ce 001](https://img.shields.io/badge/CE_001-CHECKED_IN_LEAN-7c3aed?style=for-the-badge)
![P12C 09](https://img.shields.io/badge/P12C_09-DISPROVEN-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔬 One clear exception

The rule named P12C-09 made a broad promise. It said every claimed task would reach a completed or rejected state. One valid exception is enough to defeat a promise about every task. The record CE-001 supplies the exception.

In the example, a worker claims a task and then the final step fails. The task remains claimed. It has reached neither ending. Lean checks the example and confirms the broad promise is false.

```mermaid
flowchart LR
    Q3["🟠 Q3<br/>WORKER_CLAIMED"]:::claimed
    F["⚠️ FinishClaim(r,z,q_s)<br/>fails"]:::failure
    Q3B["🟠 Q3<br/>record remains claimed"]:::claimed
    P["❌ P12C-09<br/>Terminal Totality"]:::prop
    D["🔬 MACHINE_CHECKED_DISPROVEN"]:::disproven

    Q3 --> F --> Q3B
    Q3B -->|"valid bounded counterexample"| P
    P --> D

    classDef claimed fill:#f59e0b,stroke:#92400e,color:#111827,stroke-width:3px;
    classDef failure fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:3px;
    classDef prop fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:2px;
    classDef disproven fill:#dc2626,stroke:#7f1d1d,color:#ffffff,stroke-width:3px;
```

```math
\exists\, r:\; Q_3(r) \;\land\; FinishClaim(r) \text{ fails} \;\land\; Q_3'(r)
```

---

# 🧭 What the exception teaches

The result does not mean every task becomes stuck. Tasks can finish when the last step works. It means the design cannot promise a finish in every case. People need a way to find and recover unfinished work.

A narrower rule would say a task finishes when its final step succeeds. The narrower rule is a different statement and carries a different name. Changing the wording would not make the old promise true. The registry keeps both ideas apart.

| Field | Value |
|---|---|
| Example | `CE-001` |
| Statement tested | `P12C-09` · terminal totality |
| Starting state | Task claimed |
| Event | Final step fails |
| Result | Task remains claimed |
| Decision | `MACHINE_CHECKED_DISPROVEN` |
| Related limit | `R12F-02` |

---

# ⚖️ Limits of the finding

The example lives inside the DGM Step 12 model. It does not report a real task lost in operation. It also does not show ALLIS to be unsafe or safe. It answers one question about one rule.

Negative results deserve the same care as positive ones. They warn builders where a design needs support. They also help readers judge the rest of the work. A record with no exceptions would be harder to trust.

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Step 12 source commit | `20c8cbe175781c8a1c05d65c03977859ceca884a` |
| Step 12 final seal | `b00a954a924d3aa3490a5bcb8d4473da2b6885b8c41e116cf03545fee975c23b` |

[Lean source](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/AuthorizedAdoption/P12C09.lean) · [R1 theorem registry](theorem-registry.md) · [Fail-closed guide](../../architecture/fail-closed-semantics.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/formal-verification/authorized-adoption/counterexample-registry.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
