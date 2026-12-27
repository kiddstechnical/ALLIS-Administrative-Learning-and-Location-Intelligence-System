<div align="center">

# ALLIS — R3 Source to Runtime

### Checking the four packet fields

<br>

![Fields](https://img.shields.io/badge/FIELDS-4-7c3aed?style=for-the-badge)
![Hilbert Fields](https://img.shields.io/badge/HILBERT_FIELDS-0-0ea5e9?style=for-the-badge)
![Match](https://img.shields.io/badge/MATCH-POINT_IN_TIME-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 📦 The match

The R3 match covers the packet builder, its four fields, and the domains left outside. The function `build_judge_context_v2` creates the conversation packet. The reviewed versions share the same structure. The four fields carry the version, request, evidence, and West Virginia context. No field carries a map or people domain.

H_geo, H_p, and H_people remain outside this packet. They may still exist in other parts of the system. Builder, fields, and absent domains agree with the R3 rules at the recorded date.

| Field | Present |
|---|---|
| `schema_version` | Yes |
| `request_context` | Yes |
| `approved_evidence` | Yes |
| `wv_deliberative_context` | Yes |
| Any Hilbert domain | No |

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Judge Context Packet source structure | `7c9cc765677848685066884c47d7ef8c2adf49a5ee4c6ec32da0492f7ef0b422` |
| Gateway source | `a007f51d53b0c253260d3ca28413de00c2abd4c29ca62bde2adccda5423f5e1f` |
| Gateway release record | `1aaccf30781dc38f2ad10446bce30f3d9f8eb047a560e9b34de2cb94aa0b6f44` |
| Gateway release manifest | `213eeb4ab6511ff78d5c1df9791d46917e0c055342bc65e2ab054e4a75e5bcbc` |

[R3 theorem registry](../../formal-verification/hilbert-jcp-separation/theorem-registry.md) · [Model to source](../../formal-verification/hilbert-jcp-separation/model-to-source.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/correspondence/hilbert-jcp-separation/source-to-runtime.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
