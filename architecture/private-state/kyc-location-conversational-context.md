<div align="center">

# ALLIS — Location Privacy

### A planned way to use a general place without revealing an exact address

<br>

![Status](https://img.shields.io/badge/STATUS-PLANNED-f59e0b?style=for-the-badge)
![Exact Location](https://img.shields.io/badge/EXACT_LOCATION-SECRET-7c3aed?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 📍 Place without exposure

The location privacy plan protects an exact address, uses a general area, and relies on a verified source. A question about "my county" needs the right county and not a home address. The exact address stays in the SECRET tier. The general area gives the answer enough context. Nothing more detailed needs to move forward.

The address comes from a verified identity record, often called a KYC record. A guess or web clue never replaces it, and the feature remains planned. Protected address, general area, and verified source work together in the design.

```mermaid
flowchart LR
    A["🔴 Exact verified location"]:::s --> B["🛡️ Purpose and permission"]:::g --> C["✂️ General area only"]:::b --> D["💬 One answer"]:::q
    A -. "never passed along" .-> D
    classDef s fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:2px;
    classDef g fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef b fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:2px;
    classDef q fill:#16a34a,stroke:#166534,color:#ffffff,stroke-width:2px;
```

---

# ✂️ Only the detail a question needs

The right level of detail depends on the question, the community, and the reader. A state law calls for a state. A county service calls for a county, and neither one calls for a street. Community size matters because a general area can still point to one person. A small town may need an even broader description.

The reader matters because each recipient needs a separate permission. The model should receive the general area and never the raw address. Question, community, and reader decide how much detail is enough.

| Question | Suitable detail |
|---|---|
| Which state law applies? | State |
| Which county office can help? | County |
| What is the exact address? | Not disclosed in conversation |

---

# 🔐 Use is not disclosure

Using a location requires a purpose, a time limit, and a barrier to disclosure. The purpose explains why the answer needs a place. A new purpose calls for a new decision. The first version should keep the area for one request and then discard it. An older record also needs a date because people move.

ALLIS may use a place without naming it in the answer. The place never enters public search, research, or learning records. Purpose, time, and a firm barrier separate use from disclosure.

[H_people boundary](h-people-boundary.md) · [Fail-closed guide](../fail-closed-semantics.md) · [Roadmap](../roadmap/post-conversational-qualification-roadmap.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/private-state/kyc-location-conversational-context.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
