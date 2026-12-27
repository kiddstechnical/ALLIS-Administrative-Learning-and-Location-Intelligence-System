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

A corpus is a reviewed collection of information. This plan separates four states: a web result, a research candidate, an admitted record, and a qualified Hilbert record. Each state asks for more evidence than the one before it. The process is a design and does not run in the present release.

A web result shows only what a source says. A candidate adds enough detail for a fair review. An admitted record has passed the rules of one collection. A qualified Hilbert record meets the added rules of a named domain.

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

Reviewers look at the source, date, place, subject, and kind of information. They also check for privacy concerns and conflicts. An old statistic may still have value as history while failing as current evidence. A policy from one county may not apply in the next.

Approval is a separate step. Good evidence alone cannot place a record in permanent storage. When approval exists, ALLIS writes a receipt with the source, collection, time, and file fingerprint. The original source stays connected to every later copy.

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

Records can agree, conflict, or replace one another. ALLIS keeps those relationships in view. A newer record does not silently erase an older one. Later searches show the source and date beside the result.

Some gaps stop the review. A missing source, an unclear privacy level, or an absent approval blocks entry. The item may remain in a research archive, apart from ordinary answers. The first trial should use public, low-risk information with a clear origin.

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
