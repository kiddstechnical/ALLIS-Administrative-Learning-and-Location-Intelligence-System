<div align="center">

# ALLIS — Reference Record Details

### Methods, measurements, and limits

<br>

![Object](https://img.shields.io/badge/OBJECT-SEPARATE_FROM_EVIDENCE-7c3aed?style=for-the-badge)
![Methods](https://img.shields.io/badge/METHODS-STATED-0ea5e9?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔬 Object, method, and result

A reliable finding keeps the object, the method, and the result apart. The object is the exact source or program under study. Its fingerprint shows which version is involved. The method explains how someone measured the object. A careful method allows others to repeat the work.

The result reports what the method finds. A count of 102 points means little without the graph and method behind it. Object, method, and result need one another, but they are not the same.

---

# 📐 The A5 study

The A5 study maps program paths, sorts possible effects, and leaves its final theorem open. Four path graphs show how selected parts of the code move from step to step. They hold 102 points and 107 links, with no unsupported path in the set. A second review looks at 76 possible effects. It locates 47 in the source and leaves 29 unresolved.

The final theorem about those effects is not established. The counts prepare the ground for a proof and do not replace it. Mapped paths, sorted effects, and an open theorem describe the study today.

| Measure | Result | Meaning |
|---|---:|---|
| Paths studied | 4 | Selected parts of one source version |
| Points | 102 | Steps in the program |
| Links | 107 | Possible moves between steps |
| Unsupported paths | 0 | Within the four graphs |
| Possible effects | 76 | 47 located · 29 unresolved |

```mermaid
flowchart LR
    A["📌 Qualified source anchor<br/>35f1aa55…"]:::source
    B["🧊 Protected domain frozen"]:::freeze
    C["🕸️ Directed CFG frozen<br/>102 nodes · 107 edges"]:::paths
    D["🧮 Effect candidates<br/>76 → 47 + 29"]:::reduce
    E["🔍 Effect-sink adjudication"]:::future
    F["📐 Dominance / cut theorem"]:::future
    G["🤖 Machine-checked theorem"]:::future
    H["🔗 Source correspondence"]:::future
    I["🖥️ Runtime correspondence"]:::future

    A --> B --> C --> D --> E --> F --> G --> H --> I

    classDef source fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:3px;
    classDef freeze fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef paths fill:#c4b5fd,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef reduce fill:#e9d5ff,stroke:#9333ea,color:#581c87,stroke-width:2px;
    classDef future fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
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
| Step 12 final seal | `b00a954a924d3aa3490a5bcb8d4473da2b6885b8c41e116cf03545fee975c23b` |
| Publication file | `d6ab63522f9080fae440578ebbb6ed42140595155c9a30253f5b8eeeef8009b7` |
| A5 source tree | `36dd9f2425db4b23bacfce1cb258603cace25f1b` |
| A5 source graph | `08327d6fc77a1c5d18fd1d086b71b0ad95aa0cd86db652052e33cc3e0296cb66` |
| Publication payload | `04ebb5bc1f97cbf56b8722fea9bcc7e7303cac2f5b467510d7a821d84d4a3c3c` |

[Reference records](README.md) · [A5 limits](../../claims/nonclaims-and-residuals.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/acceptance/qualified-baseline/qualified-baseline-manifest.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
