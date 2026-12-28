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

A named domain has a subject, a record, and a boundary. The subject tells what kind of information the domain holds. H_geo concerns places, while H_people concerns individuals. The record names the source, maker, user, and privacy level. Lean models part of this record.

The boundary shows where the domain may operate. None of the named domains enters live conversation today. Subject, record, and boundary explain a domain better than its name alone.

| Domain | Meaning | In live conversation |
|---|---|---|
| `H_geo` | Geographic and spatial information | No |
| `H_p` | Civic information in a separate service | No |
| `H_people` | Protected information about people | Owner's own records, beside the packet |
| `H_commons` | Community information | No |
| `H_App` | Application information | No |
| `H_civic` | Civic label awaiting review | No |
| `H_state` | System label awaiting review | No |
| `H_t`, `H_time` | Two time labels, kept separate | No |

---

# 🔗 Fair comparison

A fair comparison needs the same method, a compatible meaning, and permission. Two vectors should come from the same producer rules. Different methods can give the same numbers for different reasons. Their subjects should also make sense together. A distance between unrelated records may have no useful meaning.

Permission decides whether anyone may make the comparison. The Lean module `HilbertFoundations` includes an example where equal vectors are still refused. Method, meaning, and permission matter as much as the numbers.

---

# 🛡️ Six separate permissions

Permission in this design covers keeping, using, and sharing information. Keeping includes saving a record and retrieving it later. Those are two separate actions with separate approvals. Using includes support for an answer and entry into the packet. A useful record may still have no approval for either one.

Sharing includes disclosure to a person and publication to everyone. Approval for a private reader does not reach the public. Keeping, using, and sharing divide into six actions, and none approves another.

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
