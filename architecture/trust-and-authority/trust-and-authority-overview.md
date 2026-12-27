<div align="center">

# ALLIS — Trust and Authority

### How ALLIS decides who may do what

<br>

![Trust](https://img.shields.io/badge/TRUST-IS_NOT_PERMISSION-7c3aed?style=for-the-badge)
![Approval](https://img.shields.io/badge/APPROVAL-ONE_EXACT_ACTION-0ea5e9?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🤝 Trust begins the conversation

Trust, permission, and action are connected, but they are not the same. Trust may show a source is authentic. It does not give permission to share the source. Permission names a person, a purpose, and a target. It should read like a complete sentence.

Action happens only when the permission fits the present need. A trusted person can still receive a no. Trust opens the discussion, permission settles it, and action follows the decision.

```mermaid
flowchart TB
    EXT["👤 EXTERNAL / PRIVATE STATE<br/>people · records · services · institutions"]:::external

    ID["🔑 IDENTITY + AUTHENTICATION<br/>who / what is involved?"]:::identity

    IN["🛡️ INWARD AUTHORITY<br/>use · purpose · recipient · disclosure · retention"]:::inward

    CORE["🧠 GOVERNED COMPUTATION<br/>reasoning · evidence · evaluation"]:::compute

    CAND["🧪 CANDIDATE STATE<br/>proposal ≠ permission"]:::candidate

    WRITE["🔐 WRITE AUTHORITY<br/>semantic commitment · exact target · prestate · fresh authority"]:::write

    QUAL["✅ QUALIFIED / CONTROLLED STATE"]:::qualified

    OUT["🌐 PUBLICATION AUTHORITY<br/>eligibility · minimization · provenance · projection scope"]:::outward

    READ["📦 GOVERNED READ PLANE<br/>immutable publication · authorized route"]:::read

    PUB["🔎 PUBLIC EVIDENCE / GUI"]:::public

    EXT --> ID --> IN --> CORE --> CAND --> WRITE --> QUAL --> OUT --> READ --> PUB

    classDef external fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef identity fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef inward fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:3px;
    classDef compute fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:3px;
    classDef candidate fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef write fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:3px;
    classDef qualified fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:3px;
    classDef outward fill:#eab308,stroke:#854d0e,color:#111827,stroke-width:3px;
    classDef read fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
    classDef public fill:#2563eb,stroke:#1e3a8a,color:#ffffff,stroke-width:2px;
```

---

# 🧾 Where authority comes from

Good authority has an origin, a separation of roles, and an honest description. The origin shows who gave the approval. A reader should be able to trace it. Separate roles keep a program from approving itself. The part checking a signature cannot create one.

An honest description tells who signed. One owner holds both approval roles in the present release, so the result is not an independent review. Origin, separate roles, and honesty give an approval its meaning.

```mermaid
flowchart TB
    ISS["🏛️ Issuer / authority source"]:::issuer
    BASIS["📜 Governance / policy basis"]:::basis
    SUBJ["👤 Actor / subject / resource"]:::subject
    SCOPE["🎯 Operation · target · purpose · recipient"]:::scope
    SEM["🧾 Committed semantics"]:::sem
    TIME["⏱️ Time · expiry · replay state"]:::time
    OBJ["🔐 Authority object"]:::obj
    VERIFY["🔑 Verification path"]:::verify
    LIFE["1️⃣ Lifecycle<br/>fresh · reserved · consumed · spent"]:::life
    REC["🧾 Receipt / evidence"]:::receipt

    ISS --> OBJ
    BASIS --> OBJ
    SUBJ --> OBJ
    SCOPE --> OBJ
    SEM --> OBJ
    TIME --> OBJ
    OBJ --> VERIFY
    VERIFY --> LIFE
    LIFE --> REC

    classDef issuer fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef basis fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef subject fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef scope fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef sem fill:#e9d5ff,stroke:#9333ea,color:#581c87,stroke-width:2px;
    classDef time fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef obj fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:3px;
    classDef verify fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef life fill:#facc15,stroke:#854d0e,color:#111827,stroke-width:2px;
    classDef receipt fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:2px;
```

---

# 🔑 Signing and checking

A digital signature confirms the signer, protects the contents, and supports one-time use. It works like a seal on an envelope. A valid seal points to the holder of the signing key. A changed letter breaks the match with the contents. The match does not show the contents are wise.

ALLIS marks a one-time approval as spent before the change proceeds. A copy of the old approval then has no effect. Signer, contents, and one-time use all matter when ALLIS checks a signature.

```mermaid
flowchart LR
    I["🔐 External / independent issuing authority"]:::issuer
    A["📜 Signed authority object"]:::object
    N["🛡️ Runtime verifies"]:::verify
    W["👷 Worker verifies / consumes"]:::verify
    X["🔧 Protected application"]:::apply

    I --> A --> N --> W --> X

    N -. "does not become" .-> I
    W -. "does not become" .-> I

    classDef issuer fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:3px;
    classDef object fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef verify fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef apply fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
```

---

# 🚦 The decision

A protected action depends on the right person, the right target, and the right moment. The person must hold authority for the action. Past success earns no automatic privilege. The target must match the one named in the approval. Permission for one file does not cover another.

The moment must fall within the approved time and condition. Any missing answer stops the action and leaves a reason. Person, target, and moment must agree before ALLIS moves ahead.

```mermaid
flowchart TD
    A["🧩 Protected transition requested"]:::start
    B{"Identity / provenance<br/>sufficient?"}:::q
    C{"Required use / disclosure /<br/>operation authority valid?"}:::q
    D{"Policy affirmatively denies?"}:::q
    E{"Required dependency<br/>available?"}:::q
    F{"Semantic commitment / target /<br/>prestate / replay valid?"}:::q
    G["✅ Transition permitted<br/>within exact scope"]:::pass

    W["🔒 WITHHELD / NOT_AUTHORIZED"]:::withheld
    X["⛔ BLOCKED / DENIED"]:::blocked
    U["📴 UNAVAILABLE"]:::unavailable
    R["❓ UNRESOLVED"]:::unresolved

    A --> B
    B -- "No / incomplete" --> R
    B -- "Yes" --> C
    C -- "No" --> W
    C -- "Yes" --> D
    D -- "Yes" --> X
    D -- "No" --> E
    E -- "No" --> U
    E -- "Yes" --> F
    F -- "No" --> W
    F -- "Yes" --> G

    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:3px;
    classDef q fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef pass fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:3px;
    classDef withheld fill:#f9a8d4,stroke:#db2777,color:#831843,stroke-width:2px;
    classDef blocked fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef unavailable fill:#cbd5e1,stroke:#475569,color:#0f172a,stroke-width:2px;
    classDef unresolved fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
```

| Statement | What it supports |
|---|---|
| The signature is valid | The signer and contents match |
| The test passed | The behavior met the test |
| The theorem is proven | The rule follows from its assumptions |
| The approval is valid | One exact action may proceed |

[Authority planes](../authority-planes.md) · [Fail-closed guide](../fail-closed-semantics.md) · [R1 theorem registry](../../formal-verification/authorized-adoption/theorem-registry.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/trust-and-authority/trust-and-authority-overview.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
