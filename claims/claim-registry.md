<div align="center">

# ALLIS — Claim Registry

### What the evidence supports today

<br>

![Claims](https://img.shields.io/badge/CLAIMS-70-7c3aed?style=for-the-badge)
![Every Claim](https://img.shields.io/badge/EVERY_CLAIM-HAS_A_LIMIT-0ea5e9?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🧾 How to read a claim

A claim in this registry has a plain meaning, a level of evidence, and a limit. The plain meaning tells what the project is prepared to say. A short ID makes the statement easy to find. The level shows whether support comes from a test, a proof, or an observation. A tested claim should not be repeated as a proven one.

The limit ties the claim to its date, source, and conditions. The [nonclaims page](nonclaims-and-residuals.md) gathers those limits in one place. Meaning, evidence, and limit should always travel together.

```mermaid
flowchart BT
    A["🛠️ IMPLEMENTED"]:::l1
    B["👁️ OBSERVED"]:::l2
    C["🧪 DEMONSTRATED"]:::l3
    D["📐 FORMALLY SPECIFIED"]:::l4
    E["✅ PROVEN"]:::l5
    F["🤖 MACHINE-CHECKED"]:::l6
    G["🔗 CORRESPONDENCE-VERIFIED"]:::l7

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

# 🟢 The running release

The claims about R0232 rest on matching files, passing questions, and checked proofs. All 618 program files match the approved release. The match does not prove the code correct. Three acceptance questions pass. Three questions cannot measure every possible answer.

Lean accepts 772 stated theorems, and a GitHub computer rebuilds them. The owner holds both approval roles, so the release has no independent review. Files, questions, and proofs support the release within clear edges.

| ID | Claim | Status |
|---|---|---|
| `REL-001` | Release R0232 is live on one computer with nine main program parts | `OBSERVED` |
| `REL-002` | All 618 installed program files match the approved release | `OBSERVED` |
| `REL-003` | Three acceptance questions pass, including one about private memory | `DEMONSTRATED` |
| `REL-004` | Twenty-one models contribute to each ordinary answer | `DEMONSTRATED` |
| `REL-005` | Lean accepts 772 distinct stated theorems | `MACHINE_CHECKED` |
| `REL-006` | A GitHub computer rebuilds all 114 proof files with the same results | `MACHINE_CHECKED` |
| `REL-007` | In the H_people design, two people's memories never overlap | `MACHINE_CHECKED` |
| `REL-008` | In the memory path model, only the owner's signed-for memories reach the models | `MACHINE_CHECKED` |
| `REL-009` | The memory path model and the R0227 memory programs agree over 50,000 random test steps | `DEMONSTRATED` |
| `REL-010` | In the memory sync model, a deleted memory never returns unless its owner saves it again | `MACHINE_CHECKED` |
| `REL-011` | The memory sync model and the R0232 sync programs agree over 1,800 random test steps | `DEMONSTRATED` |

[Live release](../acceptance/closeout/r0232-live-release.md) · [Lean companion](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean)

---

# 🧭 System rules

| ID | Claim | Status |
|---|---|---|
| `SYS-001` | No single code version describes all of ALLIS | `DEMONSTRATED` |
| `SYS-002` | Each level of evidence has its own meaning | Documented rule |
| `SYS-003` | A match with a running program belongs to its date | `DEMONSTRATED` |
| `SYS-004` | The whole system is unproven | `SYSTEM_PROVEN=NO` |

---

# 🟪 Conversation rules

| ID | Claim | Status |
|---|---|---|
| `CHAT-001` | `TCHAT-A` · The server supplies identity | `MACHINE_CHECKED` |
| `CHAT-002` | `TCHAT-B` · The browser cannot change identity | `MACHINE_CHECKED` |
| `CHAT-003` | `TCHAT-C` · A missing user number stays missing | `MACHINE_CHECKED` |
| `CHAT-004` | `TCHAT-D` · Two identities stay separate | `MACHINE_CHECKED` |
| `CHAT-005` | `TCHAT-E` · Chat creates no governing power | `MACHINE_CHECKED` |
| `CHAT-006` | `TCHAT-F` · Chat cannot release SECRET information | `MACHINE_CHECKED` |

---

# 📍 Hilbert separation rules

| ID | Claim | Status |
|---|---|---|
| `HJCP-001` | `spatial_sandbox_to_hgeo_static_value_plane` · Reviewed map data supports the static H_geo layer | `MACHINE_CHECKED` |
| `HJCP-002` | `happ_x_hgeo_static_admission_correspondence` · H_App and H_geo have a static relation | `MACHINE_CHECKED` |
| `HJCP-003` | `current_jcp_has_exactly_four_top_level_fields` · The modeled packet has four fields | `MACHINE_CHECKED` |
| `HJCP-004` | `current_jcp_has_no_hilbert_tensor_or_spatial_field_names` · No field carries a Hilbert, tensor, or spatial name | `MACHINE_CHECKED` |
| `HJCP-005` | `current_jcp_no_hilbert_admission` · The packet admits no Hilbert domain | `MACHINE_CHECKED` |
| `HJCP-006` | `current_hgeo_not_admitted_to_jcp` · H_geo is not in the packet | `MACHINE_CHECKED` |
| `HJCP-007` | `current_hp_not_admitted_to_jcp` · H_p is not in the packet | `MACHINE_CHECKED` |
| `HJCP-008` | `current_hpeople_not_admitted_to_jcp` · H_people is not in the packet | `MACHINE_CHECKED` |
| `HJCP-009` | `hp_is_not_hgeo` · H_p and H_geo are different labels | `MACHINE_CHECKED` |
| `HJCP-010` | `hpeople_is_not_hgeo` · H_people and H_geo are different labels | `MACHINE_CHECKED` |
| `HJCP-011` | `r10_static_hgeo_candidate_is_not_live_jcp_admission` · Static H_geo is not live H_geo | `MACHINE_CHECKED` |
| `HJCP-012` | `static_hgeo_qualification_does_not_self_authorize` · Static approval cannot turn itself into live approval | `MACHINE_CHECKED` |
| `HJCP-013` | `absent_current_field_blocks_live_admission` · A missing field blocks entry | `MACHINE_CHECKED` |
| `HJCP-014` | `source_history_or_static_candidate_cannot_override_current_nonadmission` · An older or static record cannot override the present answer | `MACHINE_CHECKED` |

---

# 📐 H384

| ID | Claim | Status |
|---|---|---|
| `H384-001` | Reviewed vector collections use 384 numbers | `OBSERVED` |
| `H384-002` | The H384 space is adopted, and its twelve results pass | `MACHINE_CHECKED` |
| `H384-003` | Named domains are not proven subspaces | Documented limit |
| `H384-004` | Rules for typed views are modeled in Lean and not active in conversation | `MACHINE_CHECKED` for the model |

---

# 🔐 DGM Step 12

The DGM claims cover a model, a set of matches, and an exception. The model studies eleven source files. It decides twelve statements about controlled change. Two programs match the source files at the recorded date. Two safety rules also match observed behavior.

The exception shows a claimed task can stay unfinished. DGM is halted, so these claims do not describe an active program. Model, matches, and exception give the full shape of the DGM record.

| ID | Claim | Status |
|---|---|---|
| `DGM-001` | The Step 12 model belongs to one source commit | `CORRESPONDENCE_VERIFIED` |
| `DGM-002` | Twelve statements have decisions: 11 proven and 1 disproven | `MACHINE_CHECKED` |
| `DGM-003` | `T12D-A` · A successful change has every safeguard | `MACHINE_CHECKED` |
| `DGM-004` | `T12D-B` · A bad approval is not published | `CORRESPONDENCE_VERIFIED` |
| `DGM-005` | `T12D-C` · An empty work area produces no change | `CORRESPONDENCE_VERIFIED` |
| `DGM-006` | `P12C-09` · Every claimed task finishes | `MACHINE_CHECKED_DISPROVEN` |
| `DGM-007` | Two reviewed containers match 11 of 11 source files | `CORRESPONDENCE_VERIFIED` at the recorded date |
| `DGM-008` | The public trust key matches its record | `CORRESPONDENCE_VERIFIED` |
| `DGM-009` | The governance view matches its record | `CORRESPONDENCE_VERIFIED` |
| `DGM-010` | All 15 formal duties have a decision | `CLOSED` |
| `DGM-011` | No real approved change has been observed | `NOT_OBSERVED` |
| `DGM-012` | Every fact used for approval belongs inside the approval | `FORMALLY_SPECIFIED` |

---

# 🌐 Publication Step 17

| ID | Claim | Status |
|---|---|---|
| `PUB-001` | Step 17 meets 25 of 25 goals | `GREEN_COMPLETE` |
| `PUB-002` | The publication and page have recorded identities | `OBSERVED` |
| `PUB-003` | The direct and public copies match | `CORRESPONDENCE_VERIFIED` |
| `PUB-004` | The public route is read-only | `DEMONSTRATED` |
| `PUB-005` | The final network check passes | `OBSERVED` |
| `PUB-006` | Closing the work changes no program | `OBSERVED` |
| `PUB-007` | The evidence portal is reachable at its final check | `OBSERVED` at the recorded date |
| `PUB-008` | New public features need a new project | `CLOSED` |

---

# 📚 Workstream F and A5

| ID | Claim | Status |
|---|---|---|
| `WF-001` | Workstream F is closed | `CLOSED` |
| `WF-002` | The closed work belongs to one source commit | `DEMONSTRATED` |
| `WF-003` | The closing permission works once | `DEMONSTRATED` |
| `WF-004` | Closing the work changes no program | `OBSERVED` |
| `WF-005` | More work under the closed scope needs new permission | `CLOSED` |

| ID | Claim | Status |
|---|---|---|
| `A5-001` | A5 has one source commit and tree | Identified source |
| `A5-002` | Four paths form graphs with 102 points and 107 links | `DEMONSTRATED` |
| `A5-003` | The graph has one recorded fingerprint | Recorded identity |
| `A5-004` | A review sorts 76 possible effects into 47 located and 29 unresolved | `DEMONSTRATED` |
| `A5-005` | The final A5 theorem remains open | Open |

---

# 👤 Privacy and planned work

| ID | Claim | Status |
|---|---|---|
| `PRIV-001` | Private information needs identity and permission before it moves | Documented rule |
| `PRIV-002` | Older private-memory tests do not grant present permission | Documented limit |

| ID | Claim | Status |
|---|---|---|
| `ALR-001` | Automated web research is a plan | Planned |
| `ALR-002` | A web result does not become trusted knowledge on its own | Documented rule |
| `KYCLOC-001` | Exact home location belongs to the SECRET tier | Documented rule |
| `KYCLOC-002` | Use of a general area needs separate permission | Planned |

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Workstream F source commit | `65b9f7dbd594ec9d225152aabd705eefc9216dbb` |
| Workstream F closing authority record | `aa817d40cac62d3f89784e9a2c0b3d9010b6e9ace6fecfc6dc304264a77656d8` |
| A5 source commit | `35f1aa5586e1a23e1ab88f4d757c451b44506893` |
| A5 source tree | `36dd9f2425db4b23bacfce1cb258603cace25f1b` |
| A5 source graph | `08327d6fc77a1c5d18fd1d086b71b0ad95aa0cd86db652052e33cc3e0296cb66` |
| Step 12 source commit | `20c8cbe175781c8a1c05d65c03977859ceca884a` |
| Lean R1 proof commit | `71ee78982c918145ca73850170a4c2a8a447170d` |
| Step 12 source tree | `8d0840f076e84b4033ff398f602fb81a6d6e29f2` |
| NBB container | `851a55dbbd78ea36c711099df39a1e975884bfbc22d26bd916827f2e64cebe48` |
| Worker container | `abcda93ad26be00c6d987f14abddd887147caa7785b9c8c9810981fa17a8371d` |
| Public trust object | `4809a1af3dd8fad1767dc5a8a9d67aa763388a055e00ec818c15f9fe0321fbb5` |
| Governance object | `26523c0bad40ff06a75c62a802f20195295534764dce45cfa6acdcdaecc3fcc2` |
| Publication file | `d6ab63522f9080fae440578ebbb6ed42140595155c9a30253f5b8eeeef8009b7` |
| Publication payload | `04ebb5bc1f97cbf56b8722fea9bcc7e7303cac2f5b467510d7a821d84d4a3c3c` |
| Lean R2 commit | `c1a18b2e5fbe2e288d8b91dafe18668392bc787d` |
| Lean R2 tree | `e325bfdd78cd6903dbfb3a8c15130af26de5cd9f` |
| Lean R3 commit | `6f4a7de303e2d80c3d94a28a8d82e696387bf4b2` |
| Lean R3 tree | `f5ffcb3fd693cbed60c1bd9dc966f868472707d4` |
| Judge Context Packet source structure | `7c9cc765677848685066884c47d7ef8c2adf49a5ee4c6ec32da0492f7ef0b422` |

---

[ALLIS home](../README.md) · [Current state](../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/claims/claim-registry.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
