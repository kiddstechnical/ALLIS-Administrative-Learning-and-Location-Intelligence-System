<div align="center">

# ALLIS — Controlled Change Evidence

### Records from DGM Step 12

<br>

![Step 12](https://img.shields.io/badge/STEP_12-CLOSED-22c55e?style=for-the-badge)
![Dgm](https://img.shields.io/badge/DGM-HALTED-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔐 What this folder holds

The controlled-change folder identifies the files, checks the rules, and records the limits. Eleven source files form the study. One commit fixes their versions. Trust and governance records show which key and rules the programs use. Separate records compare the rules with observed behavior.

The limits page names what the study cannot support. DGM is halted, and no real approved change is observed. Files, rules, and limits give the DGM evidence its shape.

```mermaid
flowchart LR
    P["💡 Candidate proposed"]:::proposal
    E["🧪 Candidate evaluated"]:::evidence
    A["🔐 Independent authorization"]:::authority
    V["🛡️ Runtime verification"]:::verify
    G["🔧 Governed application"]:::apply
    R["🧾 Receipt + evidence"]:::receipt

    P --> E
    E -->|"does not create authority"| A
    A --> V
    V -->|"only if all checks pass"| G
    G --> R

    classDef proposal fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef evidence fill:#fef3c7,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef authority fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:3px;
    classDef verify fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef apply fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:2px;
    classDef receipt fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px;
```

| Record | Question |
|---|---|
| [Source identity](source-identity.md) | Which files were studied? |
| [Trust key](trust-anchor.md) | Which public key checks an approval? |
| [Governance view](governance-view.md) | Do the rules in use match the sealed rules? |
| [Theorem matches](post-a8-theorem-correspondence-registry-r1.md) | Which rules match observed behavior? |
| [Limits](residuals.md) | What remains open? |
| [Final seal](step12-final-seal.md) | What closes the study? |

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/evidence/governed-evolution/README.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
