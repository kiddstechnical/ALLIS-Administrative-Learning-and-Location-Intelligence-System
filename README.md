<div align="center">

# ALLIS

### Administrative Learning and Location Intelligence System

<br>

![Allis](https://img.shields.io/badge/ALLIS-LIVE_ON_LOCAL_COMPUTER-22c55e?style=for-the-badge)
![Lean](https://img.shields.io/badge/LEAN-772_STATED_THEOREMS-7c3aed?style=for-the-badge)
![Rebuild](https://img.shields.io/badge/REBUILD-PASS_ON_GITHUB-22c55e?style=for-the-badge)
![Dgm](https://img.shields.io/badge/DGM-HALTED-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · West Virginia**

</div>

---

# 👋 Welcome to ALLIS

ALLIS is an administrative intelligence system built on place, evidence, and permission. Every place carries its own history, people, and rules, so an answer for one county may be wrong for the next. ALLIS keeps the location beside the information to protect its meaning. Evidence shows where a claim begins and how far it can travel. Each record names its source, its date, and its limits.

Permission decides who may use the information and for what purpose. A person's saved memories serve only their owner, and one switch turns them off. Place, evidence, and permission together form the foundation of ALLIS.

---

# 🧭 Choose your path

| Your question | Start here |
|---|---|
| 🟢 What is running today? | [Current state](CURRENT.md) |
| 🌈 What is the main idea? | [The authority planes](#-the-authority-planes) |
| 💬 How does a question become an answer? | [From question to answer](#-from-question-to-answer) |
| 🟪 What does the mathematics show? | [Formal verification guide](formal-verification/README.md) |
| 📐 What is H384? | [H384 theorem registry](formal-verification/h384/theorem-registry.md) |
| 🛡️ How is private information protected? | [H_people boundary](architecture/private-state/h-people-boundary.md) |
| 📍 Where do the geographic ideas come from? | [Research foundations](research/README.md) |
| 🧾 Which claims does the evidence support? | [Claim registry](claims/claim-registry.md) |
| ⛔ What remains unproven? | [Nonclaims and residuals](claims/nonclaims-and-residuals.md) |

---

# 🌈 The authority planes

ALLIS guards information as it enters, as it changes, and as it leaves. Entry begins with identity, source, and purpose. The models reason only after those checks. Change begins with a proposal and needs its own approval. A useful idea still waits at this gate until someone authorizes it.

Leaving the system calls for another review. Only the approved parts of a record move to a public page. Entry, change, and departure each have a gate, and passing one never opens another.

```mermaid
flowchart TB
    A["👤 PRIVATE / EXTERNAL STATE<br/>people · place · time · information"]:::private

    B["🛡️ INWARD AUTHORITY BOUNDARY<br/>identity · provenance · disclosure authority"]:::boundary

    C["🧠 GOVERNED COMPUTATION<br/>reasoning · evidence · spatial/temporal context"]:::compute

    D["🧪 CANDIDATE / EVALUATED STATE<br/>useful, yet still unauthorized"]:::candidate

    E["🔐 GOVERNED WRITE PLANE<br/>authorization · semantic binding · one-use controls"]:::write

    F["✅ QUALIFIED / CONTROLLED STATE<br/>accepted state under defined authority"]:::qualified

    G["🌐 OUTWARD AUTHORITY BOUNDARY<br/>publication eligibility · governed projection"]:::boundary2

    H["📣 GOVERNED PUBLICATION<br/>immutable · read-only · authorized route"]:::publication

    I["🔎 PUBLIC EVIDENCE / GUI<br/>review without unrestricted ALLIS access"]:::public

    A --> B --> C --> D --> E --> F --> G --> H --> I

    classDef private fill:#ec4899,stroke:#9d174d,color:#ffffff,stroke-width:2px;
    classDef boundary fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef compute fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:2px;
    classDef candidate fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef write fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:2px;
    classDef qualified fill:#16a34a,stroke:#14532d,color:#ffffff,stroke-width:2px;
    classDef boundary2 fill:#eab308,stroke:#854d0e,color:#111827,stroke-width:2px;
    classDef publication fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:2px;
    classDef public fill:#2563eb,stroke:#1e3a8a,color:#ffffff,stroke-width:2px;
```

| Principle | Meaning |
|---|---|
| 🛡️ **State ≠ authority** | Holding information grants no right to use it. |
| 🔐 **Capability ≠ permission** | A tool able to act still needs approval. |
| 🧾 **Evidence ≠ approval** | Strong evidence informs a decision without making it. |
| 🔗 **Match ≠ permanent match** | A program needs a fresh check after any important change. |

---

# 💬 From question to answer

An answer in ALLIS moves through a guarded entrance, many models, and one final writer. The Unified Gateway confirms the signed-in person on the server. It works on one question at a time and holds up to twelve more in line. Fourteen models run on the graphics card, and seven run on the processor. Each of the 21 models gives its own response.

The LM Synthesizer reads the full set and writes one answer. If a required model leaves its work unfinished, the answer waits. A guarded entrance, many models, and one writer turn a question into a reply.

```mermaid
flowchart TB
    A["👤 AUTHENTICATED REQUEST"]:::private
    B["🛡️ UNIFIED GATEWAY"]:::boundary
    Q["⏱️ REQUEST QUEUE<br/>one active question"]:::candidate
    G["🧠 GPU PARTICIPANTS<br/>14"]:::compute
    C["🧠 CPU PARTICIPANTS<br/>7"]:::compute
    R["🧩 COLLECTIVE RESULTS<br/>21 participants"]:::compute
    S["🔗 LM SYNTHESIZER<br/>authorized dependency"]:::boundary
    O["✅ GOVERNED RESPONSE"]:::qualified
    A --> B --> Q
    Q --> G
    Q --> C
    G --> R
    C --> R
    R --> S --> O
    classDef private fill:#ec4899,stroke:#9d174d,color:#ffffff,stroke-width:2px;
    classDef boundary fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef compute fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:2px;
    classDef candidate fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef qualified fill:#16a34a,stroke:#166534,color:#ffffff,stroke-width:2px;
```

[Live release](acceptance/closeout/r0232-live-release.md) · [Conversational boundary](architecture/conversational-frontdoor/conversational-frontdoor-boundary.md) · [Gateway to synthesis](correspondence/conversational-path/gateway-to-synthesis.md)

---

# 👤 Private and public information

ALLIS protects information by sorting it, asking permission, and controlling what becomes public. Information about people falls into three tiers: SECRET, PRIVATE, and PUBLIC. Exact home locations stay in the SECRET tier. ALLIS saves each question for the person who asks it and may use it in later answers to the same person. Every use needs a fresh signature from the owner's browser, and the owner can delete a memory or turn memories off.

Publishing requires review and approval before a record reaches a read-only page. Public pages offer no route back into the private system. Sorting, permission, and careful publishing keep information in its proper place.

[H_people boundary](architecture/private-state/h-people-boundary.md) · [Location privacy](architecture/private-state/kyc-location-conversational-context.md) · [Fail-closed rules](architecture/fail-closed-semantics.md)

---

# 🔐 How change is controlled

Change in ALLIS depends on testing, independent approval, and a lasting record. Testing shows how a proposal behaves. A good test result still does not approve the change. The part making a proposal cannot approve its own work. A missing approval stops the change.

A receipt records each completed step for later review. The Darwin-Gödel Machine, or DGM, is designed to propose improvements and is halted in the running release. Testing, independent approval, and lasting records keep change under control.

```mermaid
flowchart TB
    A["💡 Candidate<br/>proposed"]:::c1
    B["🧪 Candidate<br/>evaluated"]:::c2
    C["🧾 Exact semantics<br/>committed"]:::c3
    D["🛡️ Independent<br/>authorization"]:::c4
    E["🎯 Target + prestate<br/>validated"]:::c5
    F["1️⃣ One-use / replay<br/>controls"]:::c6
    G["🔧 Governed<br/>application"]:::c7
    H["🧾 Durable<br/>receipt"]:::c8

    A --> B --> C --> D --> E --> F --> G --> H

    classDef c1 fill:#bfdbfe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef c2 fill:#a5f3fc,stroke:#0891b2,color:#164e63,stroke-width:2px;
    classDef c3 fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef c4 fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef c5 fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef c6 fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef c7 fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:2px;
    classDef c8 fill:#99f6e4,stroke:#0f766e,color:#134e4a,stroke-width:2px;
```

[Trust and authority](architecture/trust-and-authority/trust-and-authority-overview.md) · [Counterexample registry](formal-verification/authorized-adoption/counterexample-registry.md)

---

# 🪜 The validation ladder

The validation ladder separates what exists, what is tested, and what is proven. A feature can exist without anyone observing it at work. Its presence alone supports only a small claim. A test shows how the feature behaves under stated conditions. The result does not cover every place, time, or question.

A proof shows a rule follows from its assumptions. The running program still needs a comparison with the rule. Existence, testing, and proof are separate steps, and each claim names its own.

```mermaid
flowchart BT
    A["🛠️ IMPLEMENTED<br/>the capability exists"]:::l1
    B["👁️ OBSERVED<br/>seen in runtime"]:::l2
    C["🧪 DEMONSTRATED<br/>shown under defined conditions"]:::l3
    D["📐 FORMALLY SPECIFIED<br/>a mathematical object is defined"]:::l4
    E["✅ PROVEN<br/>a proposition is established"]:::l5
    F["🤖 MACHINE-CHECKED<br/>machine-executed proof/evidence supports it"]:::l6
    G["🔗 CORRESPONDENCE-VERIFIED<br/>model ↔ source ↔ runtime/observation"]:::l7

    A --> B --> C --> D --> E --> F --> G

    classDef l1 fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef l2 fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef l3 fill:#a7f3d0,stroke:#059669,color:#064e3b,stroke-width:2px;
    classDef l4 fill:#fde68a,stroke:#d97706,color:#78350f,stroke-width:2px;
    classDef l5 fill:#fdba74,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef l6 fill:#e9d5ff,stroke:#9333ea,color:#581c87,stroke-width:2px;
    classDef l7 fill:#f0abfc,stroke:#c026d3,color:#701a75,stroke-width:2px;
```

---

# 🟪 Mathematical evidence

The mathematics behind ALLIS is checked, public, and limited. Lean, a program for checking proofs, accepts all 772 distinct stated theorems. A GitHub computer rebuilds the complete set with the same results. The original files are available in a public repository. The [public run](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/actions/runs/52575903147) lets any reader see the outcome.

The theorems describe rules under stated assumptions. They do not promise a correct answer every time, and an independent review remains open. Checked, public, and limited describes the mathematics fairly.

| Theorem family | Question it answers | Registry |
|---|---|---|
| **R1 · Authorized adoption** | Can a change approve itself? | [Four principal results](formal-verification/authorized-adoption/theorem-registry.md) |
| **R2 · Conversational admission** | Can a browser choose its own identity? | [Six principal results](formal-verification/conversational-admission/theorem-registry.md) |
| **R3 · Hilbert separation** | Can static map data enter live conversation on its own? | [Fourteen principal results](formal-verification/hilbert-jcp-separation/theorem-registry.md) |
| **H384 · Common carrier** | What shared space do the vectors live in? | [Twelve results](formal-verification/h384/theorem-registry.md) |
| **H_people · Separate memories** | Can one person's memory overlap another's? | [Twenty-seven results](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/tree/main/source/r0222-h-people) |
| **Memory path · Consent and removal** | Can a memory reach the models without its owner's signature? | [Thirty-five results](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/tree/main/source/r0227-memory-path) |
| **Memory sync · Two copies** | Can a deleted memory return by itself? | [Forty-three results](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/tree/main/source/r0232-memory-sync) |
| **Complete project** | Where is each theorem? | [Inventory of 772](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/theorems/december-inventory.md) |

---

# 🧩 One system, several records

ALLIS brings together source code, proofs, and running programs, each with its own identity. Source code shows how a part is written. A commit number identifies one version of it. Proofs show which rules hold under stated conditions. Their files have fingerprints, so a changed file is easy to spot.

Running programs show what operates today. The release has a fingerprint for its 618 files, and the [object registry](acceptance/baseline-object-registry.md) lists the older records. Code, proofs, and programs stay separate, yet together they describe one system.

```mermaid
flowchart TB
    F["✅ Workstream F<br/>source baseline<br/>65b9f7db…"]:::base
    A["📐 A5<br/>proof/source anchor<br/>35f1aa55…"]:::proof
    D["🔐 Step 12<br/>production DGM source<br/>20c8cbe1…"]:::dgm

    R1["🟪 Lean R1<br/>authorized adoption"]:::lean
    R2["🟪 Lean R2<br/>conversational admission"]:::lean
    R3["🟪 Lean R3<br/>Hilbert/JCP separation"]:::lean

    FE["🟢 Release R0232<br/>December program files"]:::runtime
    GW["🧮 Lean project<br/>772 stated theorems"]:::runtime

    P["🌐 Step 17<br/>publication reference set"]:::pub

    X["🧾 PRESENT TECHNICAL RECORD<br/>joined records and the links between them"]:::current

    F --> X
    A --> X
    D --> X
    R1 --> X
    R2 --> X
    R3 --> X
    FE --> X
    GW --> X
    P --> X

    classDef base fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef proof fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:2px;
    classDef dgm fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:2px;
    classDef lean fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef runtime fill:#bae6fd,stroke:#0284c7,color:#0c4a6e,stroke-width:2px;
    classDef pub fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:2px;
    classDef current fill:#f59e0b,stroke:#92400e,color:#111827,stroke-width:3px;
```

---

# 🗺️ Place matters

Place gives ALLIS its local meaning, its local limits, and its local partners. Mount Hope and the New River Gorge offer different landscapes and needs. A map or rule from one may not fit the other. Each project sets its own privacy needs and approvals. Local authority stays with local people and institutions.

Partners bring knowledge, equipment, and care. ALLIS, Ms. Allis, and MountainShares remain three separate systems, even when they serve the same community. Meaning, limits, and partners all begin with place.

[System boundary](architecture/system-boundary/allis-system-boundary.md) · [Deployment model](architecture/deployment-model/deployment-model-overview.md) · [Research corpus](research/research-corpus-production-crosswalk.md)

---

# ⛔ Scope limits

| Subject | Present status |
|---|---|
| Whole-system proof | Not claimed · `SYSTEM_PROVEN=NO` |
| Answer accuracy in every case | Not claimed |
| Public access to the December release | Website open at [allis.pro](https://allis.pro) · accounts by invitation |
| Automatic restart after a power loss | Not available · the owner starts ALLIS |
| DGM | Halted |
| Live H_geo in conversation | Not active |
| H_people geometry in the running system | Not used · saved memories are governed records |
| Automated web research | Planned |
| Independent human review | Open |

---

# 📚 Repository map

| Folder | Contents |
|---|---|
| [`CURRENT.md`](CURRENT.md) | What is true today |
| [`acceptance/`](acceptance/current-system-manifest.md) | Accepted records and release decisions |
| [`architecture/`](architecture/authority-planes.md) | How the system is organized |
| [`claims/`](claims/claim-registry.md) | Supported claims and their limits |
| [`correspondence/`](correspondence/README.md) | Links among models, source code, and running programs |
| [`evidence/`](evidence/README.md) | Test and observation records |
| [`formal-verification/`](formal-verification/README.md) | Mathematical models and theorem registries |
| [`research/`](research/README.md) | Geographic theory and research background |
| [Lean companion](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean) | Original proofs and rebuild instructions |

---

<div align="center">

**Kidd's Technical Services**

*State does not become authority merely because it exists.*

# `SYSTEM_PROVEN=NO`

</div>
