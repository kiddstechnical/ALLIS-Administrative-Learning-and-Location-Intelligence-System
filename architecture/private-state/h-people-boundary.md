<div align="center">

# ALLIS — H_people Boundary

### How ALLIS protects information about people

<br>

![Tiers](https://img.shields.io/badge/TIERS-SECRET_PRIVATE_PUBLIC-7c3aed?style=for-the-badge)
![Private Memory](https://img.shields.io/badge/PRIVATE_MEMORY-OWNER_ONLY-0ea5e9?style=for-the-badge)
![Geometry](https://img.shields.io/badge/GEOMETRY-PROVEN_AS_A_DESIGN-22c55e?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 👤 Information about people

H_people protects information about individuals through a private area, a clear purpose, and a signed permission. It is not a public directory or a general profile. A person's saved memories open only for the same signed-in person. A record's presence gives no one else the right to use it. The purpose of each reading is one question from the owner.

The owner's browser signs a permission naming the question and the exact records. A second reading needs a new signature. A private area, a clear purpose, and a signed permission protect the people behind the records.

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

The three tiers of H_people are SECRET, PRIVATE, and PUBLIC. SECRET covers identity records, exact locations, and similar material. Its release needs verified legal authority, a matching subject, the least necessary detail, and an audit record. PRIVATE covers information a person may use in an approved conversation. Using a private fact does not make it public.

PUBLIC covers information meant for anyone to see. A record still needs its source and date after it becomes public. SECRET, PRIVATE, and PUBLIC each call for a different level of care.

| Tier | Example | Ordinary conversation |
|---|---|---|
| 🔴 SECRET | Exact home location | Not disclosed |
| 🟡 PRIVATE | A saved personal memory | Open to its owner alone, one signed use at a time |
| 🟢 PUBLIC | An approved public notice | May be used with its source |

---

# 🔑 Identity, use, and sharing

Identity, use, and sharing are three separate decisions. Identity comes from a trusted sign-in. A name typed into a message is only a claim. Use depends on the purpose, scope, and time. An expired or withdrawn permission no longer works.

Sharing depends on the person who will receive the information. Permission for one recipient does not cover another. Separate decisions about identity, use, and sharing prevent one yes from opening every door.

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

Careful use means choosing fewer records, removing extra detail, and limiting where the information goes. Permission does not open the whole collection. ALLIS selects only what the purpose requires. It then removes details the answer does not need. A smaller piece carries less risk.

Private words stay out of shared packets, public searches, maps, and ordinary logs. A shared record may show a status without showing the private content. Fewer records, less detail, and fewer destinations keep private information contained.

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

Saving a memory in ALLIS is automatic, personal, and reversible. Each question a signed-in person sends is saved word for word. Chats from before automatic saving stay out of the collection. Every record carries the name of its author. A saved question returns only to the person who wrote it.

The account page shows a person's memories and offers a way to delete them. One switch stops both the saving and the use of memories. Automatic, personal, and reversible saving leaves the final say with the owner.

```mermaid
flowchart LR
    A["👤 Signed-in person"]:::p --> B["💬 Question"]:::q --> C{"Memories on?"}:::g
    C -- "Yes" --> D["💾 Saved word for word<br/>for the author alone"]:::m
    C -- "No" --> E["⛔ Not saved"]:::s
    D --> F["🗑️ Owner may delete it"]:::o

    classDef p fill:#ec4899,stroke:#9d174d,color:#ffffff,stroke-width:2px;
    classDef q fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef g fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef m fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:2px;
    classDef s fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef o fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
```

---

# 🔏 Using a memory

Using a memory takes a close match, a fresh signature, and a last check. ALLIS compares the question with the owner's memories by meaning. Only memories near the subject go forward, up to eight at a time. The owner's browser signs for the question and the exact records without an extra step. A separate approver checks the signature and releases the records once.

The 21 models see the records for the one question and for no other person. A last check holds the answer back if the owner signs out, turns memories off, or deletes a record in use. Close match, fresh signature, and last check guard every use.

| Rule | Status |
|---|---|
| Only the owner's memories reach the models | Proven in the model · compared with the programs |
| One signature, one use | Proven in the model · compared with the programs |
| A deleted memory does not return by itself | Proven in the model · compared with the programs |
| A question on its way in as memories turn off | Not saved after the switch turns off |
| A repair of the two stored copies touches one person alone | Proven in the model · compared with the programs |
| The administrator of the computer | Can reach the stored files, though the saved words are encrypted · the working memory stays open to an administrator |

[Memory path proof](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/tree/main/source/r0227-memory-path) · [Memory sync proof](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/tree/main/source/r0232-memory-sync)

---

# 📐 The proven geometry

The mathematics of H_people gives each person a separate space, a protected memory, and a controlled way to read it. Every person has 384 dimensions of their own. Two people's memories stand at right angles, so they never overlap. Saving a memory changes only its owner's part. Forgetting empties one person's part and leaves everyone else's alone.

Reading requires the owner, along with permission still in force. Lean accepts all 27 theorems about this design, while the running system stores memories as governed records. Separate space, protected memory, and controlled reading describe the proven design.

[H_people proof](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/tree/main/source/r0222-h-people) · [Location privacy](kyc-location-conversational-context.md) · [Fail-closed guide](../fail-closed-semantics.md) · [R2 theorem registry](../../formal-verification/conversational-admission/theorem-registry.md) · [R3 theorem registry](../../formal-verification/hilbert-jcp-separation/theorem-registry.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/private-state/h-people-boundary.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
