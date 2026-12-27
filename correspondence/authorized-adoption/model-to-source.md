<div align="center">

# ALLIS — R1 Model to Source

### Matching the change rules with eleven source files

<br>

![Source Match](https://img.shields.io/badge/SOURCE_MATCH-PASS-22c55e?style=for-the-badge)
![Dgm](https://img.shields.io/badge/DGM-HALTED-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔗 The match

The R1 model describes how a proposed change earns approval. This record compares the model with eleven source files. Each modeled idea has a place in the code. The review covers the approval, target, starting condition, one-time use, and receipt.

The match belongs to one source commit. A different version would need another comparison. The record also does not show a program running the files. DGM is halted, so the match supports study rather than daily use.

```mermaid
flowchart LR
    F["📐 FORMAL MODEL<br/>DGM_PRODUCTION_AUTHORIZED_ADOPTION_MODEL_V1"]:::formal
    S["💻 SEALED PRODUCTION SOURCE<br/>20c8cbe1… · 11 files"]:::source
    R["🖥️ DEPLOYED RUNTIME<br/>separate correspondence edge"]:::runtime

    F -->|"C_FS(F,S)=1 · PASS"| S
    S -. "source-to-runtime.md" .-> R

    classDef formal fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:2px;
    classDef source fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:3px;
    classDef runtime fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
```

| Idea in the model | Where the code acts |
|---|---|
| Approval | Validation before publication |
| Target | Check before a change |
| Starting condition | Comparison with the expected file |
| One-time use | Marking the approval as spent |
| Receipt | Lasting record after the change |

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Step 12 source commit | `20c8cbe175781c8a1c05d65c03977859ceca884a` |
| Step 12 final seal | `b00a954a924d3aa3490a5bcb8d4473da2b6885b8c41e116cf03545fee975c23b` |

[Formal model](../../formal-verification/authorized-adoption/formal-model.md) · [Source to runtime](source-to-runtime.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/correspondence/authorized-adoption/model-to-source.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
