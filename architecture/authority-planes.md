<div align="center">

# ALLIS — Authority Planes

### How information crosses from one level of permission to the next

<br>

![State](https://img.shields.io/badge/STATE-IS_NOT_AUTHORITY-7c3aed?style=for-the-badge)
![Crossings](https://img.shields.io/badge/CROSSINGS-THREE-0ea5e9?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🌈 The main idea

An authority plane is a boundary between two levels of permission. Information crosses the boundary only when the right approval exists for the exact crossing. The boundary can involve a program, a policy, or a person. It works much like a border on a map, where the rules change from one side to the other.

ALLIS asks a new question at each border. Can this information enter, can this change take place, and can this result leave? A yes at one border does not carry over to the next. The diagram shows the full journey.

```mermaid
flowchart TB
    A["👤 PRIVATE / EXTERNAL STATE<br/>people · place · time · information · services"]:::private

    B["🛡️ INWARD AUTHORITY PLANE<br/>identity · provenance · use · disclosure"]:::inward

    C["🧠 GOVERNED COMPUTATION PLANE<br/>reasoning · evidence · spatial/temporal context"]:::compute

    D["🧪 CANDIDATE / EVALUATED STATE<br/>useful does not mean authorized"]:::candidate

    E["🔐 GOVERNED WRITE PLANE<br/>semantic commitment · authorization · target/prestate · one-use controls"]:::write

    F["✅ QUALIFIED / CONTROLLED STATE<br/>accepted state under defined authority"]:::qualified

    G["🌐 OUTWARD AUTHORITY PLANE<br/>publication eligibility · minimization · projection authority"]:::outward

    H["📦 GOVERNED READ / PUBLICATION PLANE<br/>immutable projection · read-only service · authorized route"]:::read

    I["🔎 PUBLIC EVIDENCE / GUI<br/>review without unrestricted ALLIS access"]:::public

    A --> B --> C --> D --> E --> F --> G --> H --> I

    classDef private fill:#ec4899,stroke:#9d174d,color:#ffffff,stroke-width:2px;
    classDef inward fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef compute fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:2px;
    classDef candidate fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef write fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:2px;
    classDef qualified fill:#16a34a,stroke:#14532d,color:#ffffff,stroke-width:2px;
    classDef outward fill:#eab308,stroke:#854d0e,color:#111827,stroke-width:2px;
    classDef read fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:2px;
    classDef public fill:#2563eb,stroke:#1e3a8a,color:#ffffff,stroke-width:2px;
```

---

# ↔️ Three protected crossings

Admission is the first crossing. It decides whether outside or private information may enter for a stated purpose. The second crossing covers change, so it decides whether a proposal may alter a protected record. Publication is the third, and it decides what may leave for public view.

Each crossing uses its own approval. An approval names the actor, the subject, the action, the purpose, and the time. It also names the target, so permission for one record does not cover another. Once spent or expired, an approval no longer opens the crossing.

| Crossing | Question |
|---|---|
| 🛡️ Admission | May this information be used here? |
| 🔐 Change | May this proposal alter a protected record? |
| 🌐 Publication | May this record become public? |

```mermaid
flowchart LR
    A["👤 External / private state"]:::a
    B["🛡️ CROSSING 1<br/>Admission authority"]:::b
    C["🧠 Governed computation<br/>+ candidate state"]:::c
    D["🔐 CROSSING 2<br/>Write authority"]:::d
    E["✅ Qualified state"]:::e
    F["🌐 CROSSING 3<br/>Publication authority"]:::f
    G["🔎 Public evidence"]:::g

    A --> B --> C --> D --> E --> F --> G

    classDef a fill:#f9a8d4,stroke:#db2777,color:#831843,stroke-width:2px;
    classDef b fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:3px;
    classDef c fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:2px;
    classDef d fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:3px;
    classDef e fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef f fill:#eab308,stroke:#854d0e,color:#111827,stroke-width:3px;
    classDef g fill:#2563eb,stroke:#1e3a8a,color:#ffffff,stroke-width:2px;
```

---

# 🧬 The authority stack

Several ideas often get blended together in ordinary software. Identity says who someone is, while authentication checks the claim. Authorization covers an action, and disclosure covers sharing information with a certain recipient. ALLIS keeps each of these apart.

The separation prevents small steps from becoming large powers. A verified person still needs approval to act. A program able to check a signature holds no power to create one. A record of an action also does not prove the action had approval.

```mermaid
flowchart TB
    I["👤 Identity<br/>Who / what is involved?"]:::id
    A["🔑 Authentication<br/>Is the claimed caller sufficiently verified?"]:::authn
    U["🛡️ Authorization<br/>May this actor perform this operation?"]:::authz
    D["🔒 Disclosure authority<br/>May this information cross to this recipient?"]:::disc
    G["⚖️ Governance authority<br/>What rule permits the transition?"]:::gov
    O["⚙️ Operation authority<br/>May this concrete action execute now?"]:::op
    P["🌐 Publication authority<br/>May qualified state become public projection?"]:::pub

    I --> A --> U
    U --> D
    U --> G
    G --> O
    D --> P

    classDef id fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef authn fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef authz fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef disc fill:#f9a8d4,stroke:#db2777,color:#831843,stroke-width:2px;
    classDef gov fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef op fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef pub fill:#99f6e4,stroke:#0f766e,color:#134e4a,stroke-width:2px;
```

---

# 🔐 Inside and outside

The write side protects what may change inside ALLIS. The read side protects what may leave. A public page can show a finished record without gaining access to the system behind it. The two sides follow similar steps in opposite directions.

DGM Step 12 supplies a studied example of the write side. Publication Step 17 supplies a studied example of the read side. Both are bounded records rather than proof of the whole system. DGM remains halted in the running release.

```mermaid
flowchart TB
    subgraph W["🔐 WRITE DIRECTION"]
        W1["Candidate"] --> W2["Evaluation"]
        W2 --> W3["Semantic commitment"]
        W3 --> W4["Authorization"]
        W4 --> W5["Controlled mutation"]
        W5 --> W6["Qualified state"]
    end

    subgraph R["🌐 READ DIRECTION"]
        R1["Qualified state"] --> R2["Publication eligibility"]
        R2 --> R3["Minimized / governed projection"]
        R3 --> R4["Immutable publication"]
        R4 --> R5["Read-only route"]
        R5 --> R6["Public evidence"]
    end

    W6 --> R1

    style W fill:#fff1f2,stroke:#ef4444,stroke-width:2px
    style R fill:#f0fdfa,stroke:#14b8a6,stroke-width:2px
```

---

# 🏘️ People, places, and institutions

Local governments, universities, nonprofits, and communities keep their own authority. ALLIS can organize evidence for their decisions, but it does not make those decisions for them. Community knowledge enriches the record. Taking part in a community process does not grant technical control.

Place works the same way. A record about a property gives ALLIS no authority over the property. Location adds meaning, and it can change which rules apply. Jurisdiction still belongs to the proper institution.

```mermaid
flowchart LR
    H["👥 Human / institutional authority"]:::human
    A["🧩 ALLIS<br/>evidence + governed computation"]:::allis
    D["📋 Human / institutional decision"]:::decision

    A -->|"evidence / analysis / provenance"| D
    H -->|"independent legal / organizational authority"| D

    A -. "does not absorb" .-> H
    H -. "does not automatically become" .-> A

    classDef human fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:3px;
    classDef allis fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:3px;
    classDef decision fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:2px;
```

---

# 🚦 When a crossing stops

A stopped crossing has a reason, and ALLIS keeps the reason visible. The request may be denied, withheld, unavailable, or still under review. Each result tells the reader something different. A missing approval never turns into a yes.

Some work can stop partway through. A claimed task may stay claimed if its final step fails. People then need to review and recover the task. The [fail-closed guide](fail-closed-semantics.md) defines every stopping state.

```mermaid
flowchart TD
    A["🛡️ Protected transition requested"]:::request
    B{"Authority + evidence<br/>sufficient?"}:::q
    C["✅ PERMITTED"]:::yes

    D{"Why not?"}:::why
    E["⛔ BLOCKED / DENIED"]:::blocked
    F["🔒 WITHHELD / NOT_AUTHORIZED"]:::withheld
    G["📴 UNAVAILABLE"]:::unavailable
    H["🟡 GOVERNED_DEGRADED"]:::degraded
    I["❓ UNRESOLVED"]:::unresolved
    J["➖ NOT_APPLICABLE"]:::na

    A --> B
    B -- "Yes" --> C
    B -- "No / incomplete" --> D

    D --> E
    D --> F
    D --> G
    D --> H
    D --> I
    D --> J

    classDef request fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef q fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:3px;
    classDef yes fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef why fill:#e5e7eb,stroke:#64748b,color:#111827,stroke-width:2px;
    classDef blocked fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef withheld fill:#f9a8d4,stroke:#db2777,color:#831843,stroke-width:2px;
    classDef unavailable fill:#cbd5e1,stroke:#475569,color:#0f172a,stroke-width:2px;
    classDef degraded fill:#fef08a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef unresolved fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef na fill:#f1f5f9,stroke:#64748b,color:#334155,stroke-width:2px;
```

```mermaid
flowchart TD
    A["📥 Incoming"] -->|"worker claims"| B["🟣 Claimed"]
    B -->|"finish succeeds"| C["✅ Completed"]
    B -->|"rejected"| D["⛔ Rejected"]
    B -->|"terminalization fails"| E["⚠️ Remains Claimed"]
    E --> F["🔧 Recovery / reconciliation required"]

    style A fill:#dbeafe,stroke:#2563eb,color:#172554
    style B fill:#ddd6fe,stroke:#7c3aed,color:#3b0764
    style C fill:#bbf7d0,stroke:#16a34a,color:#14532d
    style D fill:#fecaca,stroke:#dc2626,color:#7f1d1d
    style E fill:#fde68a,stroke:#ca8a04,color:#713f12
    style F fill:#fed7aa,stroke:#ea580c,color:#7c2d12
```

---

[ALLIS home](../README.md) · [Current state](../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/authority-planes.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
