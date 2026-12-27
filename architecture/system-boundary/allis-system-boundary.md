<div align="center">

# ALLIS — System Boundary

### What belongs to ALLIS and what remains outside

<br>

![Allis](https://img.shields.io/badge/ALLIS-ADMINISTRATIVE_INTELLIGENCE-7c3aed?style=for-the-badge)
![Outside Authority](https://img.shields.io/badge/OUTSIDE_AUTHORITY-STAYS_OUTSIDE-0ea5e9?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🧭 Drawing the line

The ALLIS boundary shows what the system contains, what it studies, and what it does not control. ALLIS contains the Gateway, the models, the evidence records, and the gates for change and publication. Those parts belong to the system. It studies information about people, places, and institutions. The information may enter only for a stated purpose.

ALLIS does not control the people or places described. A county keeps its powers, and an owner keeps a property. Contents, subjects, and limits draw a clear edge around ALLIS.

```mermaid
flowchart TB
    EXT["👤 EXTERNAL / PRIVATE / INSTITUTIONAL STATE<br/>people · places · records · services · institutions"]:::external

    IN["🛡️ INWARD PROTECTED-STATE ADMISSION BOUNDARY<br/>identity · provenance · purpose · use · disclosure · retention"]:::inward

    CORE["🧠 GOVERNED ALLIS COMPUTATION<br/>semantic · spatial · temporal · evidentiary reasoning"]:::core

    CAND["🧪 CANDIDATE / EVALUATED STATE<br/>useful ≠ authorized"]:::candidate

    WRITE["🔐 GOVERNED WRITE PLANE<br/>commitment · independent authority · target/prestate · one-use controls"]:::write

    QUAL["✅ QUALIFIED / CONTROLLED STATE<br/>accepted under defined scope"]:::qualified

    OUT["🌐 OUTWARD GOVERNED PUBLICATION BOUNDARY<br/>eligibility · minimization · provenance · projection authority"]:::outward

    READ["📦 GOVERNED READ / PUBLICATION PLANE<br/>immutable projection · isolated read service · authorized route"]:::read

    PUB["🔎 PUBLIC EVIDENCE / GUI<br/>review without unrestricted ALLIS access"]:::public

    MS["💬 CONVERSATION<br/>signed-in service<br/>reasoning · explanation · interaction"]:::ms

    EXT --> IN --> CORE --> CAND --> WRITE --> QUAL --> OUT --> READ --> PUB

    EXT --> MS
    MS -->|"governed requests / reasoning context"| CORE
    CORE -->|"governed results"| MS

    WRITE -. "does not belong to" .-> MS
    OUT -. "does not belong to" .-> MS

    classDef external fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef inward fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:3px;
    classDef core fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:3px;
    classDef candidate fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef write fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:3px;
    classDef qualified fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:3px;
    classDef outward fill:#eab308,stroke:#854d0e,color:#111827,stroke-width:3px;
    classDef read fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
    classDef public fill:#2563eb,stroke:#1e3a8a,color:#ffffff,stroke-width:2px;
    classDef ms fill:#f0abfc,stroke:#c026d3,color:#701a75,stroke-width:3px;
```

---

# 🧩 Three systems with separate roles

ALLIS, Ms. Allis, and MountainShares have separate roles, rules, and authority. ALLIS is the administrative intelligence platform of Kidd's Technical Services. Its rules cover evidence, conversation, and controlled change. Ms. Allis is an advisory system for MountainShares. Her suggestion is not an approval.

MountainShares is a community economy with its own decisions. A MountainShares vote does not change ALLIS, and an ALLIS sign-in gives no standing there. Roles, rules, and authority remain separate even when the names sound alike.

| System | Role |
|---|---|
| ALLIS | Administrative intelligence platform and general conversation |
| Ms. Allis | Advisory service for MountainShares |
| MountainShares | Separate community economy |

---

# 🛡️ What comes in

Information enters ALLIS through a check of source, permission, and privacy. Source shows where the information begins. Entry does not confirm a statement as true. Permission ties the information to a stated purpose. A new purpose needs a new decision.

Privacy controls which parts may move beyond the gate. Shared records may show a result without showing private words. Source, permission, and privacy decide how information crosses the boundary.

```mermaid
flowchart TD
    A["📥 Incoming state"]:::start

    B{"Provenance sufficient<br/>for intended use?"}:::q
    C{"Identity / subject relationship<br/>required and established?"}:::q
    D{"Use authorized<br/>for this purpose?"}:::q
    E{"Recipient / disclosure scope<br/>satisfied?"}:::q
    F{"Retention / lifecycle<br/>requirements satisfied?"}:::q

    G["✅ ADMITTED<br/>within exact scope"]:::pass

    W["🔒 WITHHELD / NOT_AUTHORIZED"]:::withheld
    U["📴 UNAVAILABLE"]:::unavailable
    R["❓ UNRESOLVED"]:::unresolved

    A --> B

    B -- "No, required evidence absent" --> R
    B -- "Dependency unavailable" --> U
    B -- "Yes" --> C

    C -- "No / not established" --> W
    C -- "Yes / not required" --> D

    D -- "No" --> W
    D -- "Yes" --> E

    E -- "No" --> W
    E -- "Yes" --> F

    F -- "No" --> W
    F -- "Yes" --> G

    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:3px;
    classDef q fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef pass fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:3px;
    classDef withheld fill:#f9a8d4,stroke:#db2777,color:#831843,stroke-width:2px;
    classDef unavailable fill:#cbd5e1,stroke:#475569,color:#0f172a,stroke-width:2px;
    classDef unresolved fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
```

---

# 🌐 What goes out

Information leaves ALLIS as a personal answer, a public record, or nothing at all. A personal answer goes only to the person who asked. It does not become a public page. A public record follows a separate review. Readers see selected fields on a read-only page.

Some information has no approval to leave. ALLIS keeps it inside and states the reason safely. Personal answers, public records, and protected information each follow a different road.

```mermaid
flowchart TB
    subgraph WRITE_SIDE["🔐 GOVERNED WRITE SIDE"]
        WC["🧪 Candidate"]:::candidate
        WA["🛡️ Write authority"]:::write
        WQ["✅ Qualified state"]:::qualified
        WC --> WA --> WQ
    end

    subgraph READ_SIDE["🌐 GOVERNED READ SIDE"]
        RQ["✅ Qualified state"]:::qualified
        RA["🛡️ Publication authority"]:::out
        RP["📦 Governed publication"]:::read
        RQ --> RA --> RP
    end

    WQ -. "same protected state boundary" .- RQ

    WX["⛔ Public write without authority"]:::blocked
    RX["⛔ Internal publication without authority"]:::blocked

    WA -. "prevents" .-> WX
    RA -. "prevents" .-> RX

    classDef candidate fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef write fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:3px;
    classDef qualified fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:3px;
    classDef out fill:#eab308,stroke:#854d0e,color:#111827,stroke-width:3px;
    classDef read fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
    classDef blocked fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
```

---

# ⏱️ Limits of place and time

The boundary changes with the project, the program, and the passage of time. A project may use only part of ALLIS. Its local map and equipment do not redefine the platform. A program change may affect an earlier match. The changed part then needs a fresh check.

Time can make a permission expire or a record grow old. Dates help readers see which evidence is current. Project, program, and time make the boundary a line to check rather than assume.

[Authority planes](../authority-planes.md) · [Deployment model](../deployment-model/deployment-model-overview.md) · [H_people boundary](../private-state/h-people-boundary.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/system-boundary/allis-system-boundary.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
