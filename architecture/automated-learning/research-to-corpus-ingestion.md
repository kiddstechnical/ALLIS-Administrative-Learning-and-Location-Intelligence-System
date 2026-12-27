<div align="center">

# ALLIS — Research to Corpus

### A planned review between finding information and keeping it

<br>

![Status](https://img.shields.io/badge/STATUS-PLANNED-f59e0b?style=for-the-badge)
![Direct Entry](https://img.shields.io/badge/DIRECT_ENTRY-NOT_ALLOWED-7c3aed?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 📚 Four different states

Information gains standing as it moves from a web result to a candidate to an admitted record. A web result shows only what a source says. It carries no approval from ALLIS. A candidate adds the source, date, place, and purpose. Those details make a fair review possible.

An admitted record passes the rules of one collection. A named Hilbert domain may ask for still more evidence. Result, candidate, and admitted record are different states and should keep different names.

```mermaid
flowchart LR
    W["WEB_RESULT"] --> C["RESEARCH_CANDIDATE"]
    C --> A["ADMITTED_CORPUS_STATE"]
    A --> H["QUALIFIED_HILBERT_STATE"]

    W -. "not equal" .-> C
    C -. "not equal" .-> A
    A -. "not equal" .-> H
```

---

# 🔍 The review

A fair review looks at quality, fit, and permission. Quality includes the source, the method, and any conflict with other evidence. A polished page can still contain a weak claim. Fit includes the right place, date, and subject. An old statistic may be good history and poor current evidence.

Permission decides whether the record may be stored. Approval creates a receipt with the source, collection, time, and fingerprint. Quality, fit, and permission must agree before a record enters.

```mermaid
flowchart TB
    A["Read-only web result"] --> B["RESEARCH_CANDIDATE"]
    B --> C["Capture source identity + query + date + scope"]
    C --> D["Evaluate provenance / relevance / freshness / conflict / privacy"]
    D --> E{"Disposition"}

    E -->|Reject| F["REJECTED"]
    E -->|Unresolved| G["RESEARCH_ONLY / HUMAN REVIEW"]
    E -->|Current response only| H["EPHEMERAL RESPONSE USE"]
    E -->|Eligible| I["Classify target corpus"]

    I --> J["Validate corpus schema"]
    J --> K["Check admission authority"]
    K --> L{"Authorized?"}

    L -->|No| M["NO CORPUS ADMISSION"]
    L -->|Yes| N["ADMITTED_CORPUS_STATE"]

    N --> O["Persist source + provenance + scope + receipt"]
    O --> P["Later governed retrieval"]

    P --> Q["Optional projection-specific qualification"]
    Q --> R["QUALIFIED H_* STATE"]
```

---

# 🗂️ Keeping the record honest

An honest collection preserves sources, shows changes, and respects doubt. The original source stays connected to every later copy. A searcher can see where a fact began. A newer record does not silently erase an older one. The collection shows whether two records agree, conflict, or replace each other.

A missing source or unclear privacy level blocks entry. The item may stay in a research archive, away from ordinary answers. Sources, changes, and doubt all remain visible in a careful collection.

| Problem | Result |
|---|---|
| Source unknown | Entry blocked |
| Date too old | Current use blocked |
| Place does not match | Blocked or moved to another collection |
| Privacy unclear | Withheld for human review |
| Approval missing | Entry blocked |

[Automated Learning Graph](automated-learning-graph.md) · [Read-only web research](read-only-web-research.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/automated-learning/research-to-corpus-ingestion.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
