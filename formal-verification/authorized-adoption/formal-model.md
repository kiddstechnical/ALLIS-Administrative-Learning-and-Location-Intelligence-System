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

A model is a simplified map of something real. This one follows a software change from outside the system to its final record. It includes the approval, the target, the starting condition, and the receipt. It leaves out everything outside the Step 12 path.

The main lesson is simple. Testing a change and approving it are separate acts. The model gives each act its own place, so neither can stand in for the other. DGM is halted, and the model remains available for study.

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

A change moves through a short list of states. It starts as an outside package and then passes validation. Next it waits, gets claimed, and reaches the final gate. After the change is applied, the task is marked complete or rejected.

One arrow points back to the claimed state. It appears when the last step fails. The arrow explains why the model cannot promise a finish every time. The counterexample registry tells the full story.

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

An approval joins several facts. It names the proposal, the target, the expected starting condition, the content, and the evaluation. It also carries a decision, a level of authority, and a time window. A signature ties the facts to an outside signer.

Each fact must still match when the change begins. A different target or a changed starting point stops the process. The approval works once and then counts as spent. The system checks signatures but does not create them.

| Idea | Not the same as |
|---|---|
| Passing a test | Approval |
| Access to a tool | Permission to use it |
| Claimed work | Finished work |
| A theorem | An observed event |
| A match today | A match forever |

---

# 📐 Main results

Three results follow from the model, along with one counterexample. A successful change has every required safeguard. A bad approval cannot reach the waiting area. An empty waiting area cannot produce a change.

These statements rest on the model's assumptions. They assume the listed checks behave as described. They do not cover every way a real computer might fail. The link between the model and the code appears in a separate record.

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
