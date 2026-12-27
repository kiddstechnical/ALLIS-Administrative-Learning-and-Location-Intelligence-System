<div align="center">

# ALLIS — Deployment Model

### How one platform serves different places

<br>

![Platform](https://img.shields.io/badge/PLATFORM-SHARED-7c3aed?style=for-the-badge)
![Local Choices](https://img.shields.io/badge/LOCAL_CHOICES-STAY_LOCAL-22c55e?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🗺️ One platform, many places

A deployment joins a shared platform with local choices and a real place. The platform supplies common rules for evidence, privacy, and permission. Those rules travel from one project to the next. Local choices include data, equipment, people, and policies. They shape a project without changing the platform.

A mountain town, a park, and a university face different conditions. Each one needs its own map and partners. Shared platform, local choices, and real place come together in every deployment.

```mermaid
flowchart TB
    A["🧠 QUALIFIED ALLIS ARCHITECTURE<br/>system boundary · state model · trust · authority · publication"]:::allis

    B["⚙️ DEPLOYMENT CONFIGURATION<br/>enabled functions · policies · scopes · interfaces"]:::config

    C["📍 LOCAL CONTEXT<br/>place · data · institutions · operating environment"]:::local

    D["🖥️ RUNTIME INFRASTRUCTURE<br/>hosts · services · networks · devices · storage"]:::runtime

    E["🏛️ EXTERNAL AUTHORITY<br/>people · institutions · governance · approvals"]:::authority

    F["🧾 DEPLOYMENT EVIDENCE<br/>installation · tests · observations · outcomes"]:::evidence

    G["📦 BOUNDED ALLIS DEPLOYMENT"]:::deployment

    A --> G
    B --> G
    C --> G
    D --> G
    E --> G
    F --> G

    classDef allis fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:4px;
    classDef config fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef local fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef runtime fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:2px;
    classDef authority fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef evidence fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef deployment fill:#facc15,stroke:#854d0e,color:#111827,stroke-width:4px;
```

---

# 🏛️ Local authority

Local authority includes site approval, financial support, and community participation. A town, landowner, or agency approves work within its own area. Approval at one site does not transfer to another. A grant pays for a defined project. The money does not redefine the platform.

Community members can report, teach, and maintain equipment. Their work does not make them system administrators. Approval, support, and participation each have a purpose and a limit.

```mermaid
flowchart LR
    P["🧠 PLATFORM<br/>Reusable ALLIS architecture"]:::platform

    D["📦 DEPLOYMENT<br/>Bounded local instantiation"]:::deployment

    L["📍 LOCAL CONTEXT<br/>place · data · people · institutions"]:::local

    I["🖥️ INFRASTRUCTURE<br/>hosts · devices · networks"]:::infra

    A["🏛️ EXTERNAL AUTHORITY<br/>site · institution · governance"]:::authority

    P --> D
    L --> D
    I --> D
    A --> D

    D -. "does not redefine" .-> P

    classDef platform fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:4px;
    classDef deployment fill:#facc15,stroke:#854d0e,color:#111827,stroke-width:4px;
    classDef local fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef infra fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:2px;
    classDef authority fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
```

---

# 🪜 Eleven stages of a deployment

A deployment moves from an idea to an approved project and then to a working service. An idea may be sound without having permission. Calling it proposed keeps the wording honest. An approved project still needs equipment, setup, and testing. Different parts may stand at different stages.

A working service needs evidence from real use. A successful first day does not prove success everywhere. Idea, approved project, and working service should never share the same label.

```mermaid
flowchart LR
    A["💡 CONCEPT"] --> B["📝 PROPOSED"] --> C["✅ APPROVED"] --> D["🔐 AUTHORIZED"]
    D --> E["📦 INSTALLED"] --> F["⚙️ CONFIGURED"] --> G["🧪 TESTED"]
    G --> H["👁️ OBSERVED"] --> I["🟢 OPERATIONAL"] --> J["📊 EVALUATED"]
    J --> K["🔁 REPLICATION-SUPPORTED"]

    style A fill:#e2e8f0,stroke:#64748b,color:#0f172a
    style B fill:#dbeafe,stroke:#2563eb,color:#172554
    style C fill:#bbf7d0,stroke:#16a34a,color:#14532d
    style D fill:#fed7aa,stroke:#ea580c,color:#7c2d12
    style E fill:#bae6fd,stroke:#0284c7,color:#0c4a6e
    style F fill:#ddd6fe,stroke:#7c3aed,color:#3b0764
    style G fill:#fde68a,stroke:#ca8a04,color:#713f12
    style H fill:#a5f3fc,stroke:#0891b2,color:#164e63
    style I fill:#22c55e,stroke:#166534,color:#ffffff
    style J fill:#14b8a6,stroke:#115e59,color:#ffffff
    style K fill:#f0abfc,stroke:#c026d3,color:#701a75
```

---

# 🧾 Evidence and change

Deployment evidence covers presence, behavior, and change over time. Presence shows equipment or software is in place. It does not show the parts work. Behavior shows what happens during a test or daily use. The record names the time and conditions.

Change over time may come from new software, equipment, or rules. A fresh check keeps old evidence from being used as new. Presence, behavior, and change give a fuller picture together.

```mermaid
flowchart TB
    P["📦 PRESENCE<br/>What exists?"]:::presence
    C["⚙️ CONFIGURATION<br/>How is it set?"]:::config
    R["🖥️ RUNTIME<br/>What actually ran?"]:::runtime
    B["🧪 BEHAVIOR<br/>What did it do?"]:::behavior
    O["📊 OUTCOME<br/>What changed or resulted?"]:::outcome
    E["🔍 EVALUATION<br/>What does the evidence support?"]:::evaluation

    P --> C --> R --> B --> O --> E

    classDef presence fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef config fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef runtime fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef behavior fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef outcome fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:2px;
    classDef evaluation fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
```

---

# 🔁 Sharing a good idea

A good idea can travel when people separate methods, local details, and fresh evidence. Methods, forms, and maintenance habits often work in more than one place. They give a new project a useful start. Permissions, partners, and equipment counts usually stay local. A new community should review each one for itself.

Fresh evidence shows whether the idea works in its new setting. Success in one valley does not promise success in the next. Methods may travel, details may change, and evidence must begin again.

```mermaid
flowchart LR
    D1["📍 Deployment A"]:::a
    E["🧾 Evidence"]:::e
    T["🔍 Transfer analysis"]:::t
    L["🏛️ Local reassessment<br/>authority · privacy · infrastructure"]:::l
    D2["📍 Deployment B"]:::b

    D1 --> E --> T --> L --> D2

    classDef a fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef e fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef t fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:3px;
    classDef l fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef b fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
```

[New River Gorge example](examples/new-river-gorge-deployment-example.md) · [System boundary](../system-boundary/allis-system-boundary.md) · [Fail-closed rules](../fail-closed-semantics.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/deployment-model/deployment-model-overview.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
