<div align="center">

# ALLIS — Cognition Rejoin Boundary

### Where three kinds of reasoning come back together

<br>

![Theorem Family](https://img.shields.io/badge/THEOREM_FAMILY-OPEN-f59e0b?style=for-the-badge)
![Jcp Fields](https://img.shields.io/badge/JCP_FIELDS-FOUR-7c3aed?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🧠 Three streams of reasoning

ALLIS design work describes three reasoning streams: prefrontal, iContainers, and psychology. Each stream looks at a question from its own angle. The rejoin boundary is the place where their results come together. Think of three creeks meeting before they reach the river.

The combined result passes through three steps. The first step gathers the inputs, the second evaluates them, and the third emits one packet named `llm_packet`. The packet then follows the ordinary path through the Gateway. No second answer system is needed.

```mermaid
flowchart TB
    A["🧭 Prefrontal result"]:::s --> D["📥 Stage"]:::b
    B["🧩 iContainers result"]:::s --> D
    C["💭 Psychology result"]:::s --> D
    D --> E["⚖️ Evaluate"]:::b --> F["📤 Emit llm_packet"]:::b --> G["🛡️ Unified Gateway"]:::g --> H["🧠 Models"]:::m --> I["✍️ LM Synthesizer"]:::g
    classDef s fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef b fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:2px;
    classDef g fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef m fill:#16a34a,stroke:#166534,color:#ffffff,stroke-width:2px;
```

---

# 🔗 What the boundary protects

Matching names do not prove matching meanings. A variable called `psychinfo` still needs a clear link to the psychology result in the model. Reviewers trace each value from its source to its use. Producing a packet also differs from having the packet used.

The Judge Context Packet keeps its four modeled fields. A cognition result may travel inside an approved field, but it cannot add a new field on its own. Reasoning gives no permission to publish, change, or disclose anything. A failed stream needs a clear label rather than a hidden gap.

| Source name | Meaning in the model |
|---|---|
| `prefrontalinfo` | Prefrontal result |
| `icontainersinfo` | iContainers result |
| `psychinfo` | Psychology result |

---

# 📐 The mathematics

The Lean project includes models for cognitive composition, dual cortex, and threshold review. Those models pass the December report. They describe rules for combining results under stated conditions. They do not complete the link between every rule and the running program.

The full theorem family remains open. Future work needs an exact list of accepted inputs, failure rules, and outputs. Each result then needs a comparison with the source code and a live observation. The dual-cortex design is not part of the running release.

[Theorem inventory](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/theorems/december-inventory.md) · [Gateway to synthesis](../../correspondence/conversational-path/gateway-to-synthesis.md) · [Roadmap](../roadmap/post-conversational-qualification-roadmap.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/cognition/cognition-rejoin-boundary.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
