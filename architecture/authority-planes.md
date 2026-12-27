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

An authority plane separates two places, asks a question, and requires an approval. It works like a border on a map, where the rules change from one side to the other. The border may involve a program, a policy, or a person. ALLIS asks whether information may enter, change, or leave. The question changes with the crossing.

Approval must fit the exact crossing. A yes at one border does not carry over to the next. Separate places, clear questions, and fitting approval define every authority plane.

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

ALLIS protects three crossings: admission, change, and publication. Admission decides whether information may enter for a stated purpose. It does not confirm the information as true. Change decides whether a proposal may alter a protected record. The approval names the target, so one record's permission does not cover another.

Publication decides what may leave for public view. Only the approved fields make the trip. Admission, change, and publication each need their own approval.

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

The authority stack separates identity, permission, and disclosure. Identity says who a person is, and authentication checks the claim. Neither one approves an action. Permission allows a certain action for a certain purpose. A verified person may still hear no.

Disclosure decides whether a certain recipient may see the information. A person may have access to a record without having the right to share it. Identity, permission, and disclosure stay apart so small steps do not become large powers.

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

The inside and outside of ALLIS have separate paths, separate checks, and separate evidence. The write side controls what may change inside. The read side controls what may leave. A change needs approval, a correct target, and a receipt. A public page needs approval, a reduced record, and a read-only route.

DGM Step 12 studies the write side, while Step 17 studies the read side. Both are limited studies, and DGM remains halted. Paths, checks, and evidence differ because reading and changing are different acts.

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

People, places, and institutions keep their own voice, authority, and responsibility. Community knowledge enriches the record with details no map can show. Taking part does not grant technical control. Governments, universities, and nonprofits hold authority within their own areas. ALLIS can organize evidence for them, but it does not decide for them.

A record about a property gives ALLIS no power over the property. Responsibility stays with the proper owner or institution. Voice, authority, and responsibility remain with the people and places themselves.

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

A stopped crossing should be safe, clear, and recoverable. Safety means a missing approval never turns into a yes. The system holds its place until the need is met. Clarity means the [reason stays visible](fail-closed-semantics.md). A request may be denied, withheld, unavailable, or under review.

Recovery matters because work can stop partway through. A claimed task may need a person to review and finish it. Safe stopping, clear reasons, and a path to recovery make failure manageable.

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
