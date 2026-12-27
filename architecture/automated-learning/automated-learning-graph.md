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

The Automated Learning Graph is a plan for filling gaps in what ALLIS knows. It begins when available information cannot answer a question well. ALLIS then names the missing piece and sets limits on the search. This feature is a design and does not run in the present release.

A gap is an honest result, not a failure. The system may answer with what it has, ask for review, or say the information is unavailable. It never fills a gap with a guess dressed as fact. The search stays as small as the question allows.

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

Every new item enters as a candidate. A candidate keeps its source, date, place, search wording, and a record of any changes. Reviewers compare it with the original need and with other sources. The result may be rejected, unresolved, useful for one answer, or ready for a later admission review.

Confidence and permission stay separate. A strong source can support an answer without earning a permanent place in the system. Admission needs its own approval, along with a receipt. Conflicting sources stay visible instead of being blended into one claim.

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

Meaning decides where accepted information belongs. A map feature may suit H_geo, while a government record may suit a civic collection. Similar vectors alone do not settle the choice. Some information belongs nowhere permanent, such as a weather report or a passing price.

Information about people calls for extra care. A fact found in public does not become part of H_people on its own. Research also cannot create or reveal a SECRET record. Each domain sets its own rules for entry.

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
