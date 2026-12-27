<div align="center">

# ALLIS — Automated Learning Graph

### A planned path from a missing fact to reviewed knowledge

<br>

![Status](https://img.shields.io/badge/STATUS-PLANNED-f59e0b?style=for-the-badge)
![Web Research](https://img.shields.io/badge/WEB_RESEARCH-NOT_ACTIVE-64748b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔬 The plan

The Automated Learning Graph is a plan to notice a gap, limit a search, and answer honestly. A gap appears when present information cannot answer a question well. ALLIS then names the missing piece. The search stays as small as the question allows. It sets limits on sources, time, and subject.

An honest answer may say the information is unavailable. A guess never takes the place of a fact. Noticing gaps, limiting searches, and answering honestly guide this planned feature.

```mermaid
flowchart TB
    A["Task / question"] --> B["Detect informational insufficiency"]
    B --> C["Localize missing information"]
    C --> D["Bound research need"]
    D --> E["Select permitted source / method"]
    E --> F["Retrieve information"]
    F --> G["Capture RESEARCH_CANDIDATE + provenance"]
    G --> H["Evaluate relevance, source, freshness, conflict, privacy"]
    H --> I{"Candidate disposition"}

    I -->|Reject| J["REJECTED"]
    I -->|Unresolved| K["UNRESOLVED / HUMAN REVIEW"]
    I -->|Bounded use only| L["EPHEMERAL ACCEPTED USE"]
    I -->|Eligible| M["Classify target corpus / H_* domain"]

    M --> N["Validate domain schema + provenance + privacy"]
    N --> O["Check admission authority"]
    O --> P{"Authorized?"}

    P -->|No| Q["NO PERSISTENT ADMISSION"]
    P -->|Yes| R["Stage / persist into target domain"]
    R --> S["Create provenance / admission receipt"]
    S --> T["Available to permitted consumers"]
```

---

# 🧪 From candidate to knowledge

New information passes through origin, comparison, and approval before ALLIS can keep it. Every item begins as a candidate with a source, date, and place. Its search wording and later changes stay attached. Reviewers compare the item with the need and with other sources. Conflicting sources remain visible.

Approval decides whether the item may be stored. A strong source may support one answer without earning a permanent place. Origin, comparison, and approval separate a candidate from lasting knowledge.

```mermaid
flowchart LR
    R["Research result"] --> C["Candidate state"]
    C --> Q["Qualification"]
    Q --> A["Accepted information"]
    A --> D["Domain admission"]
    D --> K["Qualified knowledge"]

    R -. "not equal" .-> K
    C -. "not equal" .-> K
    Q -. "does not self-authorize" .-> D
```

---

# 📍 Choosing the right home

The right home for information depends on meaning, privacy, and duration. A map feature may suit H_geo, while a government record may suit a civic collection. Similar numbers do not settle the choice. Information about people calls for extra care. A public fact does not enter H_people on its own.

Some facts, such as a weather report, lose their value quickly. Those facts may serve one answer and then disappear. Meaning, privacy, and duration point each item toward its proper home.

| Outcome | Meaning |
|---|---|
| `REJECTED` | The item does not meet the need |
| `UNRESOLVED` | The evidence stays unclear |
| `NEEDS_HUMAN_REVIEW` | A person must decide |
| `ACCEPTED_FOR_BOUNDED_USE` | The item fits a limited use |
| `ELIGIBLE_FOR_DOMAIN_ADMISSION` | The item may move to a separate admission review |

[Read-only web research](read-only-web-research.md) · [Research to corpus](research-to-corpus-ingestion.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/automated-learning/automated-learning-graph.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
