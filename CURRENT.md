<div align="center">

# ALLIS — Current State

### What is running, what is known, and what remains open

<br>

![Allis](https://img.shields.io/badge/ALLIS-LIVE_ON_LOCAL_COMPUTER-22c55e?style=for-the-badge)
![Lean](https://img.shields.io/badge/LEAN-772_STATED_THEOREMS-7c3aed?style=for-the-badge)
![Rebuild](https://img.shields.io/badge/REBUILD-PASS_ON_GITHUB-22c55e?style=for-the-badge)
![Dgm](https://img.shields.io/badge/DGM-HALTED-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🟢 At a glance

The present state of ALLIS rests on a live release, a set of 21 models, and a public mathematical record. Release R0232 runs on one computer and answers at [allis.pro](https://allis.pro) with nine main program parts. All 618 installed program files match the approved release. Twenty-one models take part in each ordinary answer. A separate writer joins their work into one reply.

Lean accepts 772 distinct stated theorems about the rules. A label such as PASS covers only the scope named beside it. A live release, 21 working models, and public mathematics describe ALLIS today, while the whole system remains unproven.

| Subject | Present state | Record |
|---|---|---|
| Running release | **LIVE** · R0232 · [allis.pro](https://allis.pro) | [Live release](acceptance/closeout/r0232-live-release.md) |
| Main program parts | 9 of 9 running at the final check | [Live release](acceptance/closeout/r0232-live-release.md) |
| Installed files | 618 of 618 match | [Live release](acceptance/closeout/r0232-live-release.md) |
| Models | 21 · 14 on the graphics card · 7 on the processor | [From question to answer](README.md#-from-question-to-answer) |
| Waiting line | 1 active question · up to 12 waiting | [Live release](acceptance/closeout/r0232-live-release.md) |
| Private memory | Encrypted · on for the signed-in person alone · signed for at each use · can be turned off | [H_people boundary](architecture/private-state/h-people-boundary.md) |
| Lean proofs | **PASS** · 772 stated theorems · 0 `sorry` | [Lean companion](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean) |
| Rebuild on another computer | **PASS** · 114 of 114 files | [Public run](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/actions/runs/52575903147) |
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

Private memory belongs to one person, serves one question at a time, and stays under its owner's control. ALLIS saves each question word for word for the person who asks it. No other account can read, use, or delete the saved words. A later question brings up only the memories close to its subject. The owner's browser signs for those exact records, and the signature works once.

The owner controls the memories from the account page. A person can read them, delete one or all, or turn them off. One owner, one question at a time, and lasting control describe private memory in ALLIS.

[H_people boundary](architecture/private-state/h-people-boundary.md) · [Memory path proof](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/tree/main/source/r0227-memory-path) · [Memory sync proof](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/tree/main/source/r0232-memory-sync)

---

# 🟪 Mathematics

The mathematics of ALLIS offers complete proofs, a public inventory, and clear limits. Lean accepts all 772 stated theorems with no unfinished steps. The project declares no axioms of its own. The [theorem inventory](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/theorems/december-inventory.md) names the standard principles behind each result. Each subject also has a registry with plain meanings.

A proof covers the rule written in Lean and its listed conditions. Matching a rule to a running program takes separate evidence. Complete proofs, an open inventory, and honest limits give the mathematics its value.

| Family | Results | Registry |
|---|---:|---|
| R1 · Authorized adoption | 3 theorems and 1 disproof | [Open](formal-verification/authorized-adoption/theorem-registry.md) |
| R2 · Conversational admission | 6 | [Open](formal-verification/conversational-admission/theorem-registry.md) |
| R3 · Hilbert separation | 14 | [Open](formal-verification/hilbert-jcp-separation/theorem-registry.md) |
| H384 · Common carrier | 12 | [Open](formal-verification/h384/theorem-registry.md) |
| Memory path · Consent and removal | 35 | [Open](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/tree/main/source/r0227-memory-path) |
| Memory sync · Two copies | 43 | [Open](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/tree/main/source/r0232-memory-sync) |

---

# 📍 Hilbert domains

The Hilbert domains share a space, carry separate meanings, and stay out of the shared packet. H384 supplies a common 384-dimensional space for vectors. A shared space does not turn a named domain into a proven subspace. H_geo, H_p, and H_people describe different kinds of information. Each name refers to its own governed collection.

The Judge Context Packet, or JCP, carries approved context to the models in four modeled fields. None of those fields belongs to a Hilbert domain, so a person's own H_people records travel beside the packet in a private lane. One space, separate meanings, and a separate packet define the domains today.

| Domain | In live conversation | Present status |
|---|---|---|
| H_geo | No | Static form qualified |
| H_p | No | Separate civic projection |
| H_people | Yes · the owner's own records in a private lane | Governed private records · geometry proven as a design |

---

# 🛣️ Open work

| Work | Status |
|---|---|
| Start after an ordinary computer restart | Set up · awaiting a full test |
| Start after a power loss | Done by the owner |
| Second save of the same words during a database outage and a power loss | Repair waits for the next release |
| Accounts for other people | Invitations not sent |
| Live H_geo | Deferred to a later release |
| Cognition theorem family | Open |
| Automated web research | Planned |
| Independent human review of the proofs | Open |

[Roadmap](architecture/roadmap/post-conversational-qualification-roadmap.md) · [Nonclaims and residuals](claims/nonclaims-and-residuals.md)

---

# 🔎 Identities

| Record | Identity |
|---|---|
| Release manifest | `6b90d69a08facf502080d156137611a2f05ce21beefbd2aa59bf67a95995a244` |
| Release descriptor | `305e14cfe7007c6f34922d5f9e16fdee0a899ff22a30cdb63b2488925f96a2d2` |
| Signed proof manifest | `07061f902e96edbca9f90a31786dfaf4e93ca0a6ec6afabc28a4e50c1764e549` |
| H384 source | `0a18db8bd8cac6aefb4064acd5d0e27f76cdb3eadaf0feb58396cf343990c9e4` |
| Lean | 4.34.0 · `293d5d0c0c3f3dded4688b3ccd6a33939ac5102b` |
| Mathlib | v4.34.0 · `5ed2965256430c3649e86755f9576b54eca72435` |

[Object registry](acceptance/baseline-object-registry.md) · [Return to ALLIS](README.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
