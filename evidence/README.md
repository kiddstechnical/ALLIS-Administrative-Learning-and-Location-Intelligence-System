<div align="center">

# ALLIS — Evidence Guide

### What was examined and where to find it

<br>

![Evidence](https://img.shields.io/badge/EVIDENCE-SUPPORTS_A_CLAIM-7c3aed?style=for-the-badge)
![Evidence](https://img.shields.io/badge/EVIDENCE-IS_NOT_APPROVAL-0ea5e9?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🧾 What counts as evidence

Good evidence has a source, a method, and a clear limit. The source names the file, program, or event examined. A fingerprint or date helps identify it. The method tells how someone made the check. Another reader should be able to follow the reasoning.

The limit tells what the evidence cannot show. A strong test may support an approval without becoming one. Source, method, and limit turn a finding into useful evidence.

```mermaid
flowchart TB
    S["💻 Qualified / sealed technical objects"]:::source

    E["🧾 Evidence<br/>What was observed, sealed,<br/>measured, or preserved?"]:::evidence

    C["🔗 Correspondence<br/>Which representations were<br/>shown to match?"]:::corr

    A["✅ Acceptance<br/>What bounded result was<br/>formally closed?"]:::acceptance

    Q["📚 Claims<br/>What may now be stated,<br/>and at what validation level?"]:::claims

    N["🧭 Current state<br/>Composite qualified-object record"]:::current

    S --> E
    E --> C
    E --> A
    C --> Q
    A --> Q
    Q --> N

    classDef source fill:#bfdbfe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef evidence fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:3px;
    classDef corr fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef acceptance fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:2px;
    classDef claims fill:#f0abfc,stroke:#c026d3,color:#701a75,stroke-width:2px;
    classDef current fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
```

---

# 📁 Records in this folder

This folder holds current links, dated records, and public notes about private material. The activation record and Lean companion describe December. They show the release and its mathematics. Older folders describe conversation, controlled change, maps, and publication. Their dates and fingerprints show which programs they cover.

Conversations, passwords, and signing keys stay out of view. The launch archive and signed runtime record are not published. Current links, dated records, and careful public notes make up the evidence collection.

| Subject | Record |
|---|---|
| December release | [Activation](../acceptance/closeout/r0222-production-activation.md) |
| December mathematics | [Lean companion](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean) |
| Conversation rules | [R2 evidence](conversational-admission/r2-qualification.md) |
| Conversation service | [Front door evidence](conversational-frontdoor/current-production-state.md) |
| Hilbert separation | [R3 evidence](hilbert-jcp-separation/r3-qualification.md) |
| Controlled change | [DGM evidence](governed-evolution/README.md) |
| Publication | [Publication evidence](publication/README.md) |

---

[ALLIS home](../README.md) · [Current state](../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/evidence/README.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
