<div align="center">

# ALLIS — Correspondence Guide

### Checking whether the plan matches the system

<br>

![Match](https://img.shields.io/badge/MATCH-NEEDS_EVIDENCE-7c3aed?style=for-the-badge)
![Match](https://img.shields.io/badge/MATCH-BELONGS_TO_A_DATE-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔗 What correspondence means

Correspondence compares a rule with code, code with a program, and a program with behavior. A review shows where the code carries out the rule. A sound proof does not guarantee matching code. Fingerprints show whether a program uses the reviewed files. Matching files do not prove every behavior.

An observation shows what the program does under stated conditions. The observation covers only those conditions. Rule, code, program, and behavior form the chain checked by correspondence.

```mermaid
flowchart TB

    subgraph ADOPT["🔐 AUTHORIZED ADOPTION"]
        A1["📐 Formal model"]:::formal
        A2["💻 Sealed source"]:::source
        A3["🖥️ Observed runtime"]:::runtime
        A4["👁️ Theorem-specific observation"]:::observation
        A1 -->|"model → source"| A2
        A2 -->|"source → runtime"| A3
        A3 -->|"runtime behavior"| A4
    end

    subgraph R2["💬 R2 CONVERSATIONAL ADMISSION"]
        R21["📐 R2 formal model"]:::formal
        R22["💻 /api/chat + auth source"]:::source
        R23["🖥️ Current runtime behavior"]:::runtime
        R21 -->|"model → source"| R22
        R22 -->|"source → runtime"| R23
    end

    subgraph R3["🧭 R3 HILBERT/JCP SEPARATION"]
        R31["📐 R3 formal model"]:::formal
        R32["💻 build_judge_context_v2"]:::source
        R33["🖥️ Current four-field JCP"]:::runtime
        R34["🗺️ Static H_geo state"]:::qualified
        R31 -->|"model → source"| R32
        R32 -->|"source → runtime"| R33
        R34 -->|"qualified static state"| R33
    end

    subgraph CHAT["🧠 CONVERSATIONAL DOWNSTREAM PATH"]
        C1["🚪 Unified Gateway"]:::service
        C2["🧩 BBB"]:::runtime
        C3["🤖 llm20production"]:::runtime
        C4["🧠 LM Synthesizer"]:::runtime
        C5["💬 response"]:::qualified
        C1 --> C2 --> C3 --> C4 --> C5
    end

    subgraph READ["🌐 GOVERNED PUBLICATION"]
        Q["✅ Qualified state"]:::qualified
        P["📦 Governed publication"]:::publication
        D["🔒 Direct service"]:::service
        H["🌐 Public HTTPS"]:::http
        G["🔎 GUI"]:::gui
        Q -->|"governed projection"| P
        P -->|"served body"| D
        D -->|"authorized route"| H
        H -->|"live consumption"| G
    end

    classDef formal fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:2px;
    classDef source fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:2px;
    classDef runtime fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef observation fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef qualified fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef publication fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
    classDef service fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef http fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef gui fill:#f0abfc,stroke:#c026d3,color:#701a75,stroke-width:2px;
```

---

# 🧭 Records in this folder

The records in this folder have a subject, a date, and a limit. Each record follows one path, such as identity or publication. Its title names the subject. Many matches belong to October programs. The December release has a match for all 607 files, but its links to older rules need separate review.

A changed file ends the earlier match. The older record then becomes history rather than a present fact. Subject, date, and limit tell a reader how to use each record.

| Path | Record |
|---|---|
| R1 rules to source | [Model to source](authorized-adoption/model-to-source.md) |
| R1 source to programs | [Source to runtime](authorized-adoption/source-to-runtime.md) |
| R2 source to programs | [Conversation identity](conversational-admission/source-to-runtime.md) |
| R3 source to programs | [Hilbert separation](hilbert-jcp-separation/source-to-runtime.md) |
| Gateway to answer | [Conversation path](conversational-path/gateway-to-synthesis.md) |
| Record to public page | [Publication path](publication/source-to-publication-to-http-to-gui.md) |

[Evidence guide](../evidence/README.md) · [Claim registry](../claims/claim-registry.md)

---

[ALLIS home](../README.md) · [Current state](../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/correspondence/README.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
