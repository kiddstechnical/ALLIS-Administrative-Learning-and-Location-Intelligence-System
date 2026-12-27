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

Many questions depend on location. A person asking about "my county" needs an answer for the right county, not a display of a home address. This plan lets ALLIS use a general area while the exact location stays protected. The feature is planned and is not active in the present release.

The exact address comes from a verified identity record, often called a KYC record. It belongs to the SECRET tier of H_people. Technical access does not change the tier. A web clue or a guess never replaces the verified record.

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

Geographers choose a scale to fit the question, and this plan does the same. A state law calls for a state. A county service calls for a county. Neither one calls for a street.

A general area can still identify someone in a small community. The review therefore considers the person and the place together. The model should receive the general area and never the raw address. Any larger use needs a new review.

| Question | Suitable detail |
|---|---|
| Which state law applies? | State |
| Which county office can help? | County |
| What is the exact address? | Not disclosed in conversation |

---

# 🔐 Use is not disclosure

ALLIS may use a place to choose the right answer without naming it. Using the place does not make it public. The first version should keep the area for one request and then discard it. Longer storage needs its own purpose, time limit, and approval.

Location stays out of public search, research collections, and learning records. An old location may be wrong, so the record needs a date. A missing permission means ALLIS answers without the location. A mismatch between the person and the record stops the use entirely.

[H_people boundary](h-people-boundary.md) · [Fail-closed guide](../fail-closed-semantics.md) · [Roadmap](../roadmap/post-conversational-qualification-roadmap.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/private-state/kyc-location-conversational-context.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
