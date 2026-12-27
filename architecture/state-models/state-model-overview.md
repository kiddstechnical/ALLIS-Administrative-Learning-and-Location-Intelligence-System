<div align="center">

# ALLIS — State Model

### The kinds of information ALLIS tracks and how they change

<br>

![Information](https://img.shields.io/badge/INFORMATION-FIVE_KINDS-7c3aed?style=for-the-badge)
![Changes](https://img.shields.io/badge/CHANGES-NEED_AUTHORITY-0ea5e9?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🧠 More than stored data

The state of information includes its meaning, its setting, and its origin. Meaning tells what a statement says. A flood warning, for example, describes danger and action. Setting includes the place, time, and people affected. A true warning may still be old or apply to another county.

Origin names the source and the path the information follows. A reader can then judge how much trust it deserves. Meaning, setting, and origin make information more than a stored line of text.

```mermaid
flowchart TB
    subgraph CONTENT["INFORMATION / CONTEXT STATE"]
        S["🧠 Semantic / informational"]:::semantic
        G["📍 Geographic / spatial"]:::geo
        T["⏱️ Temporal"]:::time
        H["👤 Person-linked"]:::people
        M["🧾 Memory / provenance"]:::memory
    end

    subgraph CONTROL["CROSS-CUTTING CONTROL STATE"]
        A["🛡️ Governance / authority state"]:::authority
        E["🔎 Evidence / validation state"]:::evidence
    end

    subgraph LIFE["LIFECYCLE / OPERATIONAL STATE"]
        C["🧪 Candidate"]:::candidate
        CL["🟣 Claimed"]:::claimed
        Q["✅ Qualified / controlled"]:::qualified
        R["🔧 Recovery / reconciliation"]:::recovery
    end

    subgraph PUBLICATION["PUBLICATION STATE"]
        PE["🌐 Publication-eligible"]:::eligible
        PP["📦 Governed projection"]:::projection
        PUB["🔎 Public / served publication"]:::public
    end

    S --> C
    G --> C
    T --> C
    H --> C
    M --> C

    A -. constrains .-> C
    A -. constrains .-> CL
    A -. constrains .-> Q
    A -. constrains .-> PE
    A -. constrains .-> PP

    E -. characterizes .-> C
    E -. characterizes .-> Q
    E -. characterizes .-> PE
    E -. characterizes .-> PUB

    C --> CL
    C --> Q
    CL --> Q
    CL --> R
    R --> CL

    Q --> PE --> PP --> PUB

    classDef semantic fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef geo fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef time fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef people fill:#f9a8d4,stroke:#db2777,color:#831843,stroke-width:2px;
    classDef memory fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef authority fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:3px;
    classDef evidence fill:#a5f3fc,stroke:#0891b2,color:#164e63,stroke-width:2px;
    classDef candidate fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef claimed fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:3px;
    classDef qualified fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:3px;
    classDef recovery fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:3px;
    classDef eligible fill:#eab308,stroke:#854d0e,color:#111827,stroke-width:2px;
    classDef projection fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
    classDef public fill:#2563eb,stroke:#1e3a8a,color:#ffffff,stroke-width:3px;
```

| Kind | Question |
|---|---|
| 🧠 Meaning | What does it say? |
| 📍 Place | Where does it apply? |
| ⏱️ Time | When is it valid? |
| 👤 People | Whom does it concern? |
| 🧾 Origin | Where did it come from? |

---

# 🔄 How state changes

A change moves from proposal to approval to result. A proposal begins as a candidate. Testing shows how it behaves but does not approve it. Approval permits one exact change to one exact target. If the target changes first, the old approval no longer fits.

The result receives its own record. A receipt shows what the system did and when. Proposal, approval, and result stay separate so nothing moves ahead by accident.

```mermaid
flowchart LR
    E["📥 External / represented state"]:::external
    A["🛡️ Admitted state"]:::admitted
    C["🧪 Candidate"]:::candidate
    CL["🟣 Claimed"]:::claimed
    Q["✅ Qualified"]:::qualified
    PE["🟡 Publication eligible"]:::eligible
    P["📦 Projected"]:::projected
    PUB["🌐 Public"]:::public

    E -->|"inward admission"| A
    A -->|"governed computation"| C
    C -->|"claim / work reservation"| CL
    C -->|"qualified without worker claim where applicable"| Q
    CL -->|"terminal success"| Q
    Q -->|"publication eligibility"| PE
    PE -->|"governed projection"| P
    P -->|"served / routed"| PUB

    CL -. "terminalization failure" .-> R["🔧 Recovery"]:::recovery
    R -. "reconcile" .-> CL

    classDef external fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef admitted fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef candidate fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef claimed fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:3px;
    classDef qualified fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:3px;
    classDef eligible fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef projected fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
    classDef public fill:#2563eb,stroke:#1e3a8a,color:#ffffff,stroke-width:3px;
    classDef recovery fill:#facc15,stroke:#854d0e,color:#111827,stroke-width:3px;
```

---

# 🟣 Unfinished work

Unfinished work needs a visible state, an honest rule, and a path to recovery. A claimed task has started but has no final result. ALLIS keeps the task visible instead of calling it complete. Lean confirms a claimed task can stay unfinished when its last step fails. The example rules out any promise of automatic completion.

A person can review the task and decide what to do next. Recovery then becomes part of the design rather than an afterthought. Visibility, honesty, and recovery keep unfinished work from being lost.

```mermaid
flowchart TD
    A["📥 Incoming"]:::incoming
    B["🟣 Claimed"]:::claimed
    C["✅ Completed"]:::complete
    D["⛔ Rejected"]:::rejected
    E["⚠️ Claimed but not terminalized"]:::warning
    F["🔧 Recovery / reconciliation"]:::recovery
    G["🟣 Re-evaluated claimed state"]:::claimed

    A -->|"worker claims"| B
    B -->|"finish succeeds"| C
    B -->|"explicit rejection"| D
    B -->|"terminalization fails"| E
    E --> F --> G

    classDef incoming fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef claimed fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:3px;
    classDef complete fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:2px;
    classDef rejected fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef warning fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:3px;
    classDef recovery fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:3px;
```

---

# 🌐 Becoming public

A record becomes public through review, reduction, and a separate copy. Review checks privacy, source, and purpose. An accepted internal record does not skip this step. Reduction leaves only the approved fields. Private details remain behind.

The public copy receives its own fingerprint and date. Reading it changes nothing inside ALLIS. Review, reduction, and a separate copy protect both the record and its readers.

```mermaid
flowchart LR
    Q["✅ Qualified internal state"]:::qualified
    E["🟡 Publication eligibility"]:::eligible
    M["✂️ Minimized public projection"]:::projection
    I["#️⃣ Immutable publication identity"]:::identity
    S["🔒 Served read-only publication"]:::served
    H["🌐 Public HTTP body"]:::http
    G["🔎 GUI consumption"]:::gui

    Q --> E --> M --> I --> S --> H --> G

    classDef qualified fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:3px;
    classDef eligible fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef projection fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
    classDef identity fill:#a5f3fc,stroke:#0891b2,color:#164e63,stroke-width:2px;
    classDef served fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef http fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef gui fill:#f0abfc,stroke:#c026d3,color:#701a75,stroke-width:2px;
```

[Authority planes](../authority-planes.md) · [Fail-closed guide](../fail-closed-semantics.md) · [Trust and authority](../trust-and-authority/trust-and-authority-overview.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/state-models/state-model-overview.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
