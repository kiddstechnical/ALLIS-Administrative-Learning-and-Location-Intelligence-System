<div align="center">

# ALLIS — Authorized Adoption Model

### A mathematical picture of a controlled change

<br>

![Model](https://img.shields.io/badge/MODEL-DGM_STEP_12-7c3aed?style=for-the-badge)
![Source Files](https://img.shields.io/badge/SOURCE_FILES-11-0ea5e9?style=for-the-badge)
![Dgm](https://img.shields.io/badge/DGM-HALTED-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🗺️ The model as a map

The formal model shows a path, separates decisions, and leaves out the wider system. It follows a change from an outside package to a final record. The path works like a simplified map. Testing and approval appear as separate decisions. Neither one can stand in for the other.

The model covers eleven source files and nothing beyond them. DGM is halted, so the model remains a subject for study. Path, decisions, and limits describe the model well.

```mermaid
flowchart LR
    C["📦 CANDIDATE<br/>proposal + content + evaluation"]:::candidate
    E["🧪 EVALUATION<br/>evidence about candidate"]:::evidence
    A["🛡️ EXTERNAL AUTHORIZATION<br/>exact candidate + target + prestate + time"]:::authority
    G["⚙️ AUTHORIZED-APPLY GATE<br/>recheck authority + target + prestate + replay"]:::gate
    M["🔧 GOVERNED APPLICATION"]:::apply
    R["🧾 RECEIPT / TERMINAL EVIDENCE"]:::receipt

    C --> E
    E -. "does not create authority" .-> A
    A --> G
    C --> G
    G --> M --> R

    classDef candidate fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:3px;
    classDef evidence fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:2px;
    classDef authority fill:#f59e0b,stroke:#92400e,color:#111827,stroke-width:3px;
    classDef gate fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:2px;
    classDef apply fill:#16a34a,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef receipt fill:#e5e7eb,stroke:#64748b,color:#111827,stroke-width:2px;
```

---

# 🪜 The states

The states of the model cover entry, work, and an ending. A change enters as an outside package and passes validation. It then waits in the approved area. A worker claims the change and brings it to the final gate. The gate checks approval before the change proceeds.

The work should end as completed or rejected. One arrow returns to the claimed state when the last step fails. Entry, work, and ending form the path, along with one important exception.

| State | Meaning |
|---|---|
| $`Q_0`$ | Outside package |
| $`Q_1`$ | Validated |
| $`Q_2`$ | Waiting |
| $`Q_3`$ | Claimed |
| $`Q_4`$ | At the approval gate |
| $`Q_{5A}`$ | Applied |
| $`Q_{6C}`$ | Completed |
| $`Q_{6R}`$ | Rejected |

```math
Q_0 \rightarrow Q_1 \rightarrow Q_2 \rightarrow Q_3 \rightarrow Q_4 \rightarrow Q_{5A} \rightarrow Q_{6C}, \qquad Q_3 \rightarrow Q_{6R}, \qquad Q_3 \rightarrow Q_3 \text{ on failure}
```

---

# 🔐 What approval contains

An approval contains an identity, a set of conditions, and a limit on use. The identity includes the proposal, content, and outside signer. A signature ties those facts together. The conditions include the target, starting point, decision, and time. Each one must still match when the change begins.

The limit allows one use. The approval then counts as spent and cannot be repeated. Identity, conditions, and limited use give an approval its force.

| Idea | Not the same as |
|---|---|
| Passing a test | Approval |
| Access to a tool | Permission to use it |
| Claimed work | Finished work |
| A theorem | An observed event |
| A match today | A match forever |

---

# 📐 Main results

The model supports a success rule, two safety rules, and one counterexample. A successful change has every required safeguard. The rule describes what must already be true. A bad approval cannot enter the approved area. An empty area cannot produce a change.

The counterexample shows a claimed task may not finish. All of these findings depend on the model's assumptions. Success, safety, and the counterexample are the main results.

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Step 12 source commit | `20c8cbe175781c8a1c05d65c03977859ceca884a` |
| Step 12 final seal | `b00a954a924d3aa3490a5bcb8d4473da2b6885b8c41e116cf03545fee975c23b` |

[R1 theorem registry](theorem-registry.md) · [Counterexample](counterexample-registry.md) · [Model to source](../../correspondence/authorized-adoption/model-to-source.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/formal-verification/authorized-adoption/formal-model.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
