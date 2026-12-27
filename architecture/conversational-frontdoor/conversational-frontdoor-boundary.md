<div align="center">

# ALLIS — Conversational Front Door

### How a signed-in question enters ALLIS

<br>

![Route](https://img.shields.io/badge/ROUTE-API_CHAT-0ea5e9?style=for-the-badge)
![Identity](https://img.shields.io/badge/IDENTITY-SET_BY_SERVER-7c3aed?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 💬 One front door

Every ordinary question enters ALLIS through one route, `/api/chat`. The person signs in first, and the server holds the record of the sign-in. The question then moves to the Unified Gateway. Other routes, such as `/chatlight` and `/api/chat/async`, serve separate purposes.

The path after the Gateway is steady. Safety and policy checks come first, followed by the models and the LM Synthesizer. The finished answer returns to the same person. An incomplete path does not produce an answer labeled complete.

```mermaid
flowchart LR
    A["🔐 Authenticated browser / session"]:::auth
    B["🌐 POST /api/chat"]:::front
    C["🚪 Unified Gateway"]:::gateway
    D["🧠 Cognition / JCP"]:::context
    E["🛡️ BBB"]:::bbb
    F["🤖 llm20production"]:::llm
    G["🧩 LM Synthesizer"]:::synth
    H["💬 Response"]:::response

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H

    classDef auth fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px;
    classDef front fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef gateway fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px;
    classDef context fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef bbb fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px;
    classDef llm fill:#fce7f3,stroke:#db2777,color:#831843,stroke-width:2px;
    classDef synth fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef response fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px;
```

---

# 🔑 Who is asking?

The server decides who is asking. A name or number typed into the browser cannot replace the signed-in identity. If no trusted sign-in exists, ALLIS does not make one up. When the account has no single user number, the number stays empty.

Two people keep two separate identities throughout the exchange. Lean checks these rules in the R2 family of six results. The proofs cover the rules as modeled. Separate records compare the rules with the running code.

---

# 🛡️ What a conversation cannot do

Signing in opens a conversation and nothing more. It gives no power to approve a change, publish a record, or reveal SECRET information. A helpful answer also creates no lasting memory by itself. Each of those actions follows its own path.

Map and people domains stay outside the packet sent to the models. H_geo, H_p, and H_people have no live field in it. A missing field means the domain is not admitted. It never means the domain is quietly present.

```mermaid
flowchart TB
    CHAT["💬 Ordinary conversation"]:::chat
    GOV["🛡️ Governance authority"]:::gov
    DGM["🔐 DGM authorized adoption"]:::dgm
    PUB["🌐 Governed publication"]:::pub
    SECRET["👤 H_people SECRET disclosure"]:::secret

    CHAT -. "does not imply" .-> GOV
    CHAT -. "does not imply" .-> DGM
    CHAT -. "does not imply" .-> PUB
    CHAT -. "does not imply" .-> SECRET

    classDef chat fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:3px;
    classDef gov fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px;
    classDef dgm fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef pub fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px;
    classDef secret fill:#fce7f3,stroke:#db2777,color:#831843,stroke-width:2px;
```

| Stage | Role | Creates authority? |
|---|---|---|
| Sign-in | Confirms the person | No |
| `/api/chat` | Accepts the question | No |
| Unified Gateway | Directs the work | No |
| Models and synthesizer | Write the answer · the service name `llm20production` is a label for 21 models | No |

[R2 theorem registry](../../formal-verification/conversational-admission/theorem-registry.md) · [R3 theorem registry](../../formal-verification/hilbert-jcp-separation/theorem-registry.md) · [Source to runtime](../../correspondence/conversational-admission/source-to-runtime.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/conversational-frontdoor/conversational-frontdoor-boundary.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
