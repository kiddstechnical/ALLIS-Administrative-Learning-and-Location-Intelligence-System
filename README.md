<div align="center">

# ALLIS

### Administrative Learning and Location Intelligence System

<br>

![Allis](https://img.shields.io/badge/ALLIS-LIVE_ON_LOCAL_COMPUTER-22c55e?style=for-the-badge)
![Lean](https://img.shields.io/badge/LEAN-667_STATED_THEOREMS-7c3aed?style=for-the-badge)
![Rebuild](https://img.shields.io/badge/REBUILD-PASS_ON_GITHUB-22c55e?style=for-the-badge)
![Dgm](https://img.shields.io/badge/DGM-HALTED-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · West Virginia**

</div>

---

# 👋 Welcome to ALLIS

ALLIS is an administrative intelligence system built around place, evidence, and permission. It answers questions while keeping track of where information comes from and who may use it. Twenty-one language models contribute to each ordinary answer, and a separate writer combines their work. The system runs on a local computer in West Virginia.

Geography gives ALLIS its foundation. Every place carries its own history, people, and rules, so information about a place needs context before anyone acts on it. ALLIS treats knowing something and having permission to use it as two separate matters. This repository explains how the system works, what the evidence supports, and where the limits lie.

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

ALLIS moves information through a series of guarded steps. Private information enters through an inward boundary, where identity, source, and permission are checked. The models then reason over approved information and produce a candidate answer or change. A useful candidate still needs its own permission before it affects anything.

Two gates protect the results. The write gate controls changes inside the system, and the outward gate controls what the public can see. Each gate asks a different question, so passing one never opens the other. The diagram follows information from a person or place to a public page.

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

A signed-in person sends a question through the Unified Gateway. The Gateway confirms the person's identity on the server, so a browser cannot choose a different one. ALLIS works on one question at a time and holds up to twelve more in a waiting line. This arrangement keeps the computer steady and keeps each answer with its owner.

Fourteen models run on the graphics card and seven run on the processor. Each model gives its own response, and all twenty-one responses go to the LM Synthesizer. The Synthesizer writes one final answer from the full set. If a required model leaves its work unfinished, the final answer waits rather than moving ahead without it.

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

[Activation record](acceptance/closeout/r0222-production-activation.md) · [Conversational boundary](architecture/conversational-frontdoor/conversational-frontdoor-boundary.md) · [Gateway to synthesis](correspondence/conversational-path/gateway-to-synthesis.md)

---

# 👤 Private and public information

ALLIS sorts information about people into three tiers: SECRET, PRIVATE, and PUBLIC. Signing in confirms who a person is, but it does not open private memory. Reading private memory requires a separate permission with a defined purpose and limit. A one-time permission closes after its single use.

Publishing follows its own path. Information becomes public only after review, approval, and placement on a read-only page. Public pages show finished records and offer no route back into the private system. Exact home locations stay in the SECRET tier, even when a general area is enough to answer a question.

[H_people boundary](architecture/private-state/h-people-boundary.md) · [Location privacy](architecture/private-state/kyc-location-conversational-context.md) · [Fail-closed rules](architecture/fail-closed-semantics.md)

---

# 🔐 How change is controlled

A proposed change passes through eight steps before it reaches a protected part of ALLIS. The steps cover testing, approval, target checks, one-time use, and a lasting receipt. The part making a proposal cannot approve its own proposal. A missing approval stops the change.

The Darwin-Gödel Machine, or DGM, is the subsystem designed to propose improvements. DGM is halted, so it proposes and applies nothing in the running release. Its mathematical record remains available for study, including one proposition shown to be false. Keeping the false result in view makes the full record more trustworthy.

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

The word "proven" carries a narrow meaning in this repository. A feature can exist, run, and pass a test without having a mathematical proof. A proof can also be sound while the running program does something different. The ladder keeps these levels of evidence apart.

Each claim in the registry names its own level. A reader can see whether a result comes from a test, a proof, or a comparison with the running system. Moving up the ladder takes new evidence at every step. No claim borrows strength from a neighboring claim.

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

Lean is a proof assistant, a program used to check mathematical reasoning one step at a time. The ALLIS project contains 667 distinct stated theorems, and Lean accepts every one. A computer supplied by GitHub also rebuilds the complete set with the same results. The [public run](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/actions/runs/52038667578) shows the outcome.

These theorems describe rules, such as who may read a memory or when an answer may move forward. They apply to the rules as written in Lean, under stated assumptions. They do not show the accuracy of every answer or the safety of the whole system. A review by an independent person remains open.

| Theorem family | Question it answers | Registry |
|---|---|---|
| **R1 · Authorized adoption** | Can a change approve itself? | [Four principal results](formal-verification/authorized-adoption/theorem-registry.md) |
| **R2 · Conversational admission** | Can a browser choose its own identity? | [Six principal results](formal-verification/conversational-admission/theorem-registry.md) |
| **R3 · Hilbert separation** | Can static map data enter live conversation on its own? | [Fourteen principal results](formal-verification/hilbert-jcp-separation/theorem-registry.md) |
| **H384 · Common carrier** | What shared space do the vectors live in? | [Twelve results](formal-verification/h384/theorem-registry.md) |
| **Complete project** | Where is each theorem? | [Inventory of 667](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/theorems/december-inventory.md) |

---

# 🧩 One system, several records

No single file or code version describes all of ALLIS. The source code, the proofs, the running programs, and the public pages each have their own identity. Each identity carries a hash, which works like a fingerprint for a file. A changed file produces a different fingerprint.

The diagram shows how these records join together. Workstream F, A5, Step 12, and Step 17 are names for separate bodies of evidence. The running release adds its own fingerprint for 607 installed program files. The [object registry](acceptance/baseline-object-registry.md) lists each record and its purpose.

```mermaid
flowchart TB
    F["✅ Workstream F<br/>source baseline<br/>65b9f7db…"]:::base
    A["📐 A5<br/>proof/source anchor<br/>35f1aa55…"]:::proof
    D["🔐 Step 12<br/>production DGM source<br/>20c8cbe1…"]:::dgm

    R1["🟪 Lean R1<br/>authorized adoption"]:::lean
    R2["🟪 Lean R2<br/>conversational admission"]:::lean
    R3["🟪 Lean R3<br/>Hilbert/JCP separation"]:::lean

    FE["💬 Current frontend<br/>production cutover"]:::runtime
    GW["🚪 Unified Gateway<br/>production cutover"]:::runtime

    P["🌐 Step 17<br/>publication reference set"]:::pub

    X["🧾 CURRENT TECHNICAL RECORD<br/>composite qualified-object + correspondence graph"]:::current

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

ALLIS supports community work across different places, including projects in Mount Hope and the New River Gorge. Each local project brings its own data, partners, privacy needs, and rules. A project uses ALLIS without redefining it. Local approval stays with local people and institutions.

ALLIS, Ms. Allis, and MountainShares are three separate systems. ALLIS is the engineering and research platform of Kidd's Technical Services. Ms. Allis is the advisory system for MountainShares, and MountainShares is a separate community economy. Permission in one system carries no weight in another.

[System boundary](architecture/system-boundary/allis-system-boundary.md) · [Deployment model](architecture/deployment-model/deployment-model-overview.md) · [Research corpus](research/research-corpus-production-crosswalk.md)

---

# ⛔ Scope limits

| Subject | Present status |
|---|---|
| Whole-system proof | Not claimed · `SYSTEM_PROVEN=NO` |
| Answer accuracy in every case | Not claimed |
| Public access to the December release | Not available |
| Automatic restart after a power loss | Not available |
| DGM | Halted |
| Live H_geo in conversation | Not active |
| Proposed H_people geometry | Awaiting its first full check |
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
