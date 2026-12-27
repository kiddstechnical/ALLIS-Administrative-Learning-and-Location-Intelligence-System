<div align="center">

# ALLIS — Hilbert Projection Rules

### A common description for each named domain

<br>

![Lean Model](https://img.shields.io/badge/LEAN_MODEL-PASS-22c55e?style=for-the-badge)
![Live Use](https://img.shields.io/badge/LIVE_USE-NOT_ACTIVE-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🧭 What the names mean

ALLIS uses names such as H_geo and H_people for different kinds of information. Each name refers to a governed view, much like a layer on a map. A road layer and a flood layer may share a grid while serving separate needs. The name alone does not prove any mathematical property.

This page describes the common record for every domain. The record names the subject, source, maker, user, privacy level, and limits. A Lean module models part of this record and its permission rules. The live conversation does not use these domains.

| Domain | Meaning | In live conversation |
|---|---|---|
| `H_geo` | Geographic and spatial information | No |
| `H_p` | Civic information in a separate service | No |
| `H_people` | Protected information about people | No |
| `H_commons` | Community information | No |
| `H_App` | Application information | No |
| `H_civic` | Civic label awaiting review | No |
| `H_state` | System label awaiting review | No |
| `H_t`, `H_time` | Two time labels, kept separate | No |

---

# 🔗 Fair comparison

A distance between two vectors has meaning only under the right conditions. Both vectors need the same producer rules and compatible subjects. The comparison also needs its own permission. Lean checks these conditions in the `HilbertFoundations` module.

One example uses two identical vectors from different producers. The numbers match, yet the comparison is still refused. The result teaches a useful lesson about data. Equal numbers do not guarantee equal meaning.

---

# 🛡️ Six separate permissions

Quality and permission remain apart. A record may pass every check and still have no approval for a certain use. Saving, reading, using in context, sharing, entering the packet, and publishing are six different actions. Permission for one says nothing about the others.

Private views also follow the least-detail rule. A view may hide, group, or shorten information before anyone sees it. Such a view need not be a linear projection in the mathematical sense. Any stronger claim must wait for a separate proof.

| Action | Needs its own permission |
|---|---|
| Save | Yes |
| Retrieve | Yes |
| Use in context | Yes |
| Disclose | Yes |
| Enter the packet | Yes |
| Publish | Yes |

[H384 theorem registry](../../formal-verification/h384/theorem-registry.md) · [Domain review plan](hilbert-qualification-plan.md) · [R3 theorem registry](../../formal-verification/hilbert-jcp-separation/theorem-registry.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/state-models/hilbert-projection-interfaces.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
