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

The front door has one route, one entry check, and one path to an answer. Every ordinary question enters through `/api/chat`. Other routes, such as `/chatlight` and `/api/chat/async`, serve separate purposes. The person signs in before the question moves ahead. The server keeps the record of the sign-in.

Policy checks, models, and the LM Synthesizer follow in order. An incomplete path does not produce an answer labeled complete. One route, one check, and one path make the front door easy to follow.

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

Identity in conversation comes from the server, stays separate, and never gets invented. The server decides who is asking. A name typed into the browser cannot replace the signed-in identity. Two people keep two identities throughout the exchange. Lean checks this rule in the R2 family.

When an account has no single user number, the number stays empty. If no trusted sign-in exists, ALLIS does not make one up. Server control, separation, and honesty protect the person asking.

---

# 🛡️ What a conversation cannot do

A conversation cannot approve a change, reveal a secret, or admit a closed domain. Signing in opens a conversation and nothing more. Approving a change follows a separate path. SECRET information also needs a separate authority. A helpful question does not unlock it.

H_geo, H_p, and H_people have no field in the packet sent to the models. A missing field means the domain is not admitted. Changes, secrets, and closed domains all stay beyond the reach of ordinary chat.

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
