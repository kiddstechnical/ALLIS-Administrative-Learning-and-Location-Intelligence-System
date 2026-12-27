<div align="center">

# ALLIS — Current State

### What is running, what is known, and what remains open

<br>

![Allis](https://img.shields.io/badge/ALLIS-LIVE_ON_LOCAL_COMPUTER-22c55e?style=for-the-badge)
![Lean](https://img.shields.io/badge/LEAN-667_STATED_THEOREMS-7c3aed?style=for-the-badge)
![Rebuild](https://img.shields.io/badge/REBUILD-PASS_ON_GITHUB-22c55e?style=for-the-badge)
![Dgm](https://img.shields.io/badge/DGM-HALTED-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🟢 At a glance

The present state of ALLIS rests on a live release, a set of 21 models, and a public mathematical record. Release R0222 runs on a local computer with nine program parts. All 607 installed program files match the approved release. Twenty-one models take part in each ordinary answer. A separate writer joins their work into one reply.

Lean accepts 667 distinct stated theorems about the rules. A label such as PASS covers only the scope named beside it. A live release, 21 working models, and public mathematics describe ALLIS today, while the whole system remains unproven.

| Subject | Present state | Record |
|---|---|---|
| Running release | **LIVE** · R0222 · local computer | [Activation](acceptance/closeout/r0222-production-activation.md) |
| Program parts | 9 of 9 running at the final check | [Activation](acceptance/closeout/r0222-production-activation.md) |
| Installed files | 607 of 607 match | [Final report](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/ALLIS-FINAL-LEAN-REPORT.md) |
| Models | 21 · 14 on the graphics card · 7 on the processor | [From question to answer](README.md#-from-question-to-answer) |
| Waiting line | 1 active question · up to 12 waiting | [Activation](acceptance/closeout/r0222-production-activation.md) |
| Private memory | Closed until a person grants permission | [H_people boundary](architecture/private-state/h-people-boundary.md) |
| Lean proofs | **PASS** · 667 stated theorems · 0 `sorry` | [Lean companion](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean) |
| Rebuild on another computer | **PASS** · 111 of 111 files | [Public run](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/actions/runs/52038667578) |
| DGM | **HALTED** | [Step 12 record](acceptance/closeout/dgm-step12-close.md) |
| Whole-system proof | **NOT CLAIMED** | [Nonclaims](claims/nonclaims-and-residuals.md) |

---

# 💬 Conversation

Conversation in ALLIS depends on a trusted sign-in, a guarded path, and an orderly line. A person signs in and sends a question through `/api/chat`. The server supplies the identity, and the browser has no power to change it. The Gateway passes the question to the models, and the LM Synthesizer writes the reply. Answers in the acceptance test take a little over two minutes.

ALLIS handles one question at a time and holds up to twelve more. Each person sees only their own answer, and full testing with a crowd remains open. Sign-in, path, and line together keep each conversation safe and in order.

```mermaid
flowchart LR
    A["👤 Signed-in person"]:::p --> B["🛡️ Unified Gateway"]:::b --> C["⏱️ Waiting line"]:::c --> D["🧠 21 models"]:::m --> E["✍️ LM Synthesizer"]:::b --> F["✅ Answer"]:::q
    classDef p fill:#ec4899,stroke:#9d174d,color:#ffffff,stroke-width:2px;
    classDef b fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef c fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef m fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:2px;
    classDef q fill:#16a34a,stroke:#166534,color:#ffffff,stroke-width:2px;
```

---

# 👤 Private memory

Private memory stays safe through a closed door, a separate permission, and clear storage rules. Ordinary conversation does not open private memory. Signing in never counts as permission to read or share SECRET information. A permission names its purpose and closes after its use. A simple button for granting permission is not available yet.

ALLIS stores private memories as records with rules attached. The proposed H_people geometry is a separate idea and awaits its first full check. A closed door, a separate permission, and clear storage rules protect private memory.

---

# 🟪 Mathematics

The mathematics of ALLIS offers complete proofs, a public inventory, and clear limits. Lean accepts all 667 stated theorems with no unfinished steps. The project declares no axioms of its own. The [theorem inventory](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/theorems/december-inventory.md) names the standard principles behind each result. Each subject also has a registry with plain meanings.

A proof covers the rule written in Lean and its listed conditions. Matching a rule to a running program takes separate evidence. Complete proofs, an open inventory, and honest limits give the mathematics its value.

| Family | Results | Registry |
|---|---:|---|
| R1 · Authorized adoption | 3 theorems and 1 disproof | [Open](formal-verification/authorized-adoption/theorem-registry.md) |
| R2 · Conversational admission | 6 | [Open](formal-verification/conversational-admission/theorem-registry.md) |
| R3 · Hilbert separation | 14 | [Open](formal-verification/hilbert-jcp-separation/theorem-registry.md) |
| H384 · Common carrier | 12 | [Open](formal-verification/h384/theorem-registry.md) |

---

# 📍 Hilbert domains

The Hilbert domains share a space, carry separate meanings, and remain outside live conversation. H384 supplies a common 384-dimensional space for vectors. A shared space does not turn a named domain into a proven subspace. H_geo, H_p, and H_people describe different kinds of information. Each name refers to its own governed collection.

The Judge Context Packet, or JCP, carries approved context to the models in four modeled fields. None of those fields belongs to a Hilbert domain, and adding H_geo requires a new release. One space, separate meanings, and a closed gate define the domains today.

| Domain | In live conversation | Present status |
|---|---|---|
| H_geo | No | Static form qualified |
| H_p | No | Separate civic projection |
| H_people | No | Governed private records · geometry proposed |

---

# 🛣️ Open work

| Work | Status |
|---|---|
| Automatic restart | Open |
| Simple permission button for private memory | Open |
| Online access for other people | Open |
| H_people geometry check | Open |
| Live H_geo | Deferred to a later release |
| Cognition theorem family | Open |
| Automated web research | Planned |
| Independent human review of the proofs | Open |

[Roadmap](architecture/roadmap/post-conversational-qualification-roadmap.md) · [Nonclaims and residuals](claims/nonclaims-and-residuals.md)

---

# 🔎 Identities

| Record | Identity |
|---|---|
| Release manifest | `aafa7e87e02ff8b594509d241269ae788f5e8f06ad535a34830d5bdde807c016` |
| Release descriptor | `83084eefd56d9a304f493fad5feccfe0f7a11f0f9ea6cce7067241507aeb04fc` |
| Signed proof manifest | `07061f902e96edbca9f90a31786dfaf4e93ca0a6ec6afabc28a4e50c1764e549` |
| H384 source | `0a18db8bd8cac6aefb4064acd5d0e27f76cdb3eadaf0feb58396cf343990c9e4` |
| Lean | 4.34.0 · `293d5d0c0c3f3dded4688b3ccd6a33939ac5102b` |
| Mathlib | v4.34.0 · `5ed2965256430c3649e86755f9576b54eca72435` |

[Object registry](acceptance/baseline-object-registry.md) · [Return to ALLIS](README.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
