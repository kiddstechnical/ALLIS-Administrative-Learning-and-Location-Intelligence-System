<div align="center">

# ALLIS — R3 Model to Source

### Matching the packet rules with the code

<br>

![Rules Mapped](https://img.shields.io/badge/RULES_MAPPED-14-7c3aed?style=for-the-badge)
![Match](https://img.shields.io/badge/MATCH-POINT_IN_TIME-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔗 From rule to code

This record links the fourteen R3 rules to the code reviewed for them. The central piece is a function named `build_judge_context_v2`. It builds the packet used for reasoning. The reviewed version produces four fields and no Hilbert field.

A fingerprint identifies the reviewed structure. Two copies with the same fingerprint have the same structure. The match belongs to the reviewed version and date. The December program needs its own comparison before the match extends to it.

| Rules | What the code shows |
|---|---|
| 1, 2 | A static map path exists outside the live packet |
| 3 | The function returns four fields |
| 4, 5 | No Hilbert, tensor, or spatial field appears |
| 6, 7, 8 | H_geo, H_p, and H_people do not enter |
| 9, 10 | The domains have separate roles |
| 11, 12 | No path turns static approval into live entry |
| 13, 14 | The present structure decides the answer |

---

# 🗺️ Static and live

Static H_geo passes through three steps called stage, evaluate, and promote. Those steps prepare a reviewed layer of place information. They do not place the layer into a conversation. The code reviewed here has no bridge between the two.

H_p follows a separate civic service. H_people follows the privacy rules for people. Each path can operate without entering the packet. Working in one place does not mean working everywhere.

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Judge Context Packet source structure | `7c9cc765677848685066884c47d7ef8c2adf49a5ee4c6ec32da0492f7ef0b422` |

[R3 theorem registry](theorem-registry.md) · [Source to runtime](../../correspondence/hilbert-jcp-separation/source-to-runtime.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/formal-verification/hilbert-jcp-separation/model-to-source.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
