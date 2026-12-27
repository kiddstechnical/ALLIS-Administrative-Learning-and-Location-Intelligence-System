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

A deployment is ALLIS set up for one place, group, or purpose. The platform supplies the shared rules for evidence, privacy, and permission. The deployment adds local data, equipment, people, and policies. Local details shape the project without changing the platform.

Geography makes this distinction practical. A mountain town, a national park, and a university face different conditions. Their maps, partners, and equipment will differ too. The shared rules allow each place to be itself.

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

Outside authority stays outside. A town, landowner, agency, or nonprofit keeps the power to approve work within its own area. ALLIS records the approval but cannot create it. Approval at one site does not transfer to another.

Money and partnership also have limits. A grant pays for a defined project and does not redefine the platform. A partner can guide local work without controlling private records. Community members can report, teach, and maintain equipment without becoming system administrators.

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

Each deployment moves through eleven stages. An idea is not an approval, and an approval is not an installation. Equipment on a wall still needs setup and testing. Clear labels keep a plan from sounding like a finished service.

Different parts can sit at different stages. The hardware may be installed while the network awaits a test. Records should name the stage of each part. A later stage needs its own evidence.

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

Evidence begins with what exists and how it is configured. It then covers what ran, how it behaved, and what changed for people. Each layer answers its own question. A running device does not show a community benefit by itself.

Conditions also change over time. New software, equipment, or rules can call for a fresh check. Reduced service is allowed only when local policy permits it. Offline information should carry its date.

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

A project in one place can teach another. Methods, forms, and maintenance habits often travel well. Permissions, partners, and equipment counts usually do not. A new community needs its own review before it adopts the design.

Good transfer starts with four questions. What belongs to the platform, what belongs to the first place, which evidence still applies, and what needs a new test? Honest answers protect the second community from borrowed assumptions. They also make the first project more useful.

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
