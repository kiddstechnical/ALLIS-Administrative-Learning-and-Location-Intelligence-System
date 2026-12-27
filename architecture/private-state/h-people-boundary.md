<div align="center">

# ALLIS — H_people Boundary

### How ALLIS protects information about people

<br>

![Tiers](https://img.shields.io/badge/TIERS-SECRET_PRIVATE_PUBLIC-7c3aed?style=for-the-badge)
![Private Memory](https://img.shields.io/badge/PRIVATE_MEMORY-PERMISSION_REQUIRED-0ea5e9?style=for-the-badge)
![Geometry](https://img.shields.io/badge/GEOMETRY-AWAITING_CHECK-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 👤 Information about people

H_people is the protected area for information connected to a person. It is not a public directory or a general profile. A record's presence gives no one the right to read, use, or share it. Each of those actions needs its own permission.

The running release keeps private memory closed during ordinary conversation. A signed-in person needs a separate permission before ALLIS reads from it. The acceptance test shows one permitted reading under a one-time permission. A second reading requires a new permission.

```mermaid
flowchart LR
    A["👤 PRIVATE / PERSON-LINKED STATE"]:::private
    B["🔐 Verified identity / subject relationship"]:::identity
    C["🛡️ Use authority"]:::authority
    D["🔒 Disclosure authority"]:::disclosure
    E["⏱️ Retention + temporal validity"]:::time
    F["🎯 Recipient + purpose + scope"]:::scope
    G["✂️ Minimization"]:::min
    H["💬 Authorized private projection<br/>recipient-specific · in-memory · bounded"]:::projection
    I["🧠 Authorized private recipient"]:::recipient

    A --> B --> C --> D --> E --> F --> G --> H --> I

    classDef private fill:#f9a8d4,stroke:#db2777,color:#831843,stroke-width:3px;
    classDef identity fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef authority fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef disclosure fill:#fecdd3,stroke:#e11d48,color:#881337,stroke-width:2px;
    classDef time fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef scope fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef min fill:#a7f3d0,stroke:#059669,color:#064e3b,stroke-width:2px;
    classDef projection fill:#f0abfc,stroke:#c026d3,color:#701a75,stroke-width:3px;
    classDef recipient fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
```

---

# 🔒 Three tiers

SECRET is the most protected tier. It covers identity records, exact locations, and similar material. Ordinary conversation cannot reveal it. Its release requires verified legal authority, a matching subject, the least necessary detail, and a permanent audit record.

PRIVATE covers information a person may use in an approved conversation. PUBLIC covers information meant for anyone to see. Using a private fact in an answer does not make it public. A move between tiers calls for a separate decision.

| Tier | Example | Ordinary conversation |
|---|---|---|
| 🔴 SECRET | Exact home location | Not disclosed |
| 🟡 PRIVATE | A saved personal memory | Closed without permission |
| 🟢 PUBLIC | An approved public notice | May be used with its source |

---

# 🔑 Identity, use, and sharing

Identity must come from a trusted sign-in. A name typed into a message is only a claim. After identity, ALLIS checks the purpose, the scope, and the time. Sharing is a further question, since permission for one recipient does not cover another.

An expired, withdrawn, or already used permission does not work. ALLIS then stops and names the reason in a safe way. It may continue without private information when policy allows. It does not look at the record first and ask later.

```mermaid
flowchart TD
    A["💬 Request contains identity-like claim"]:::request
    B{"Verified upstream identity<br/>authority available?"}:::q
    C["🔒 NOT_AUTHORIZED / WITHHELD"]:::stop
    D{"Actor resolves to<br/>authorized subject?"}:::q
    E["🔒 NOT_AUTHORIZED"]:::stop
    F["✅ Verified subject relationship<br/>available to policy boundary"]:::ok

    A --> B
    B -- "No" --> C
    B -- "Yes" --> D
    D -- "No" --> E
    D -- "Yes" --> F

    classDef request fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef q fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef stop fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef ok fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:3px;
```

---

# ✂️ Using as little as possible

Permission does not open the whole collection. ALLIS selects only the records needed for the stated purpose. It then removes extra detail before the information reaches an approved reader. A smaller piece carries less risk.

Private text stays out of shared packets, public searches, maps, research, and ordinary logs. A shared record may show a status such as complete or withheld. It does not carry the private words or a person's direct identity. The diagram separates the safe record from the private content.

```mermaid
flowchart LR
    A["👤 Private boundary result"]:::boundary

    B["✅ Safe durable metadata"]:::safe
    C["🔒 Private ephemeral content"]:::private

    B1["lane status"]:::safe
    B2["reason code"]:::safe
    B3["policy/build version"]:::safe
    B4["request-local correlation"]:::safe

    C1["private continuity text"]:::private
    C2["direct subject ID"]:::private
    C3["raw prompt / response"]:::private
    C4["private source records"]:::private

    A --> B
    A --> C

    B --> B1
    B --> B2
    B --> B3
    B --> B4

    C --> C1
    C --> C2
    C --> C3
    C --> C4

    classDef boundary fill:#ec4899,stroke:#9d174d,color:#ffffff,stroke-width:3px;
    classDef safe fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:2px;
    classDef private fill:#f9a8d4,stroke:#db2777,color:#831843,stroke-width:2px;
```

---

# 💾 Saving a memory

Reading and saving are different actions. A possible memory first waits in a staging area. Reviewers check its source, ownership, consent, and time limit. Only an approved memory moves into lasting storage.

Staging never counts as approval. A large or old group of waiting records earns no special treatment. Keeping a memory also does not grant permission to share it. Each record can expire or be withdrawn under its own rules.

```mermaid
flowchart LR
    A["📝 Candidate private record"]:::candidate
    B["📦 Staged"]:::staged
    C["🧾 Provenance review"]:::review
    D["🛡️ Consent + scope + ownership<br/>+ time + policy"]:::authority
    E["✅ Eligible for explicit promotion"]:::eligible
    F["🔒 Controlled promotion"]:::promote
    G["💾 Durable private memory"]:::memory

    X["⛔ Remain staged / reject / expire"]:::stop

    A --> B --> C --> D
    D -- "Pass" --> E --> F --> G
    D -- "Fail / incomplete" --> X

    classDef candidate fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef staged fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef review fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef authority fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef eligible fill:#a7f3d0,stroke:#059669,color:#064e3b,stroke-width:2px;
    classDef promote fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef memory fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
    classDef stop fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
```

---

# 📐 The proposed geometry

Lean checks two rules related to this boundary. Ordinary chat gives no authority to disclose SECRET information, and H_people is not admitted to the modeled packet. Both results pass in the December report. They describe the rules as modeled, not every line of running code.

A further proposal gives each person a separate 384-dimensional space. In this picture, one person's memories never overlap with another's. The proposal awaits its first full check in Lean. The running system stores governed records instead, and its protection does not depend on the proposed geometry.

[Location privacy](kyc-location-conversational-context.md) · [Fail-closed guide](../fail-closed-semantics.md) · [R2 theorem registry](../../formal-verification/conversational-admission/theorem-registry.md) · [R3 theorem registry](../../formal-verification/hilbert-jcp-separation/theorem-registry.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/private-state/h-people-boundary.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
