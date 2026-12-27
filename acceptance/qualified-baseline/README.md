<div align="center">

# ALLIS — Reference Records

### What makes a record reliable enough to build on

<br>

![Identity](https://img.shields.io/badge/IDENTITY-EXACT-7c3aed?style=for-the-badge)
![Scope](https://img.shields.io/badge/SCOPE-STATED-0ea5e9?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 📌 A fixed point

A reference record gives ALLIS a fixed point, a clear scope, and a basis for measurement. Surveyors begin from a known marker, and ALLIS begins from one exact version. A commit or fingerprint identifies it. The scope tells which source, proof, or program is under study. It also tells what lies outside.

Later measurements refer back to the same object. A good marker still does not guarantee a favorable result. Fixed point, scope, and measurement make later findings easier to trust.

---

# 🧭 Choosing the right marker

Choosing a reference record depends on the question, the date, and the object. A question about chat identity belongs with R2. A question about maps belongs with R3. An October match should not stand in for a December match. The date protects readers from borrowed evidence.

A changed file creates a new object with its own fingerprint. The older marker remains valid for its own work. Question, date, and object lead a reader to the right record.

```mermaid
flowchart TD
    Q["What claim are you trying to make?"]:::q

    FQ["Workstream-F acceptance?"]:::f
    AQ["A5 formalization?"]:::a
    DQ["Step-12 authorized adoption?"]:::d
    R2Q["R2 conversational admission?"]:::r2
    R3Q["R3 Hilbert/JCP separation?"]:::r3
    PQ["Step-17 publication or GUI?"]:::p

    F["Use 65b9f7db…"]:::f
    A["Use 35f1aa55…"]:::a
    D["Use 20c8cbe1…<br/>plus Step-12 supporting objects"]:::d
    R2["Use R2 HEAD c1a18b2e…<br/>plus R2 evidence/correspondence"]:::r2
    R3["Use R3 HEAD 6f4a7de3…<br/>plus R3 evidence/correspondence"]:::r3
    P["Use publication ID/body/frontend identities"]:::p

    Q --> FQ --> F
    Q --> AQ --> A
    Q --> DQ --> D
    Q --> R2Q --> R2
    Q --> R3Q --> R3
    Q --> PQ --> P

    classDef q fill:#facc15,stroke:#854d0e,color:#111827,stroke-width:3px;
    classDef f fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef a fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:2px;
    classDef d fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef r2 fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef r3 fill:#e9d5ff,stroke:#6d28d9,color:#3b0764,stroke-width:2px;
    classDef p fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:2px;
```

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Workstream F source commit | `65b9f7dbd594ec9d225152aabd705eefc9216dbb` |
| A5 source commit | `35f1aa5586e1a23e1ab88f4d757c451b44506893` |
| Step 12 source commit | `20c8cbe175781c8a1c05d65c03977859ceca884a` |
| Public trust object | `4809a1af3dd8fad1767dc5a8a9d67aa763388a055e00ec818c15f9fe0321fbb5` |
| Governance object | `26523c0bad40ff06a75c62a802f20195295534764dce45cfa6acdcdaecc3fcc2` |
| Publication file | `d6ab63522f9080fae440578ebbb6ed42140595155c9a30253f5b8eeeef8009b7` |
| Lean R2 commit | `c1a18b2e5fbe2e288d8b91dafe18668392bc787d` |
| Lean R3 commit | `6f4a7de303e2d80c3d94a28a8d82e696387bf4b2` |
| Lean R2 tree | `e325bfdd78cd6903dbfb3a8c15130af26de5cd9f` |
| Lean R3 tree | `f5ffcb3fd693cbed60c1bd9dc966f868472707d4` |
| A5 source tree | `36dd9f2425db4b23bacfce1cb258603cace25f1b` |
| A5 source graph | `08327d6fc77a1c5d18fd1d086b71b0ad95aa0cd86db652052e33cc3e0296cb66` |
| Step 12 final seal | `b00a954a924d3aa3490a5bcb8d4473da2b6885b8c41e116cf03545fee975c23b` |
| Publication payload | `04ebb5bc1f97cbf56b8722fea9bcc7e7303cac2f5b467510d7a821d84d4a3c3c` |

[Detailed manifest](qualified-baseline-manifest.md) · [Object registry](../baseline-object-registry.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/acceptance/qualified-baseline/README.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
