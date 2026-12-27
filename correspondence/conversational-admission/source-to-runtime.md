<div align="center">

# ALLIS — R2 Source to Runtime

### Checking the identity rules in a running service

<br>

![Identity](https://img.shields.io/badge/IDENTITY-SET_BY_SERVER-7c3aed?style=for-the-badge)
![Match](https://img.shields.io/badge/MATCH-POINT_IN_TIME-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 💬 The match

This record compares the R2 rules with the October conversation service. The service confirms the sign-in before it accepts a message. The server then adds the identity. A request without a sign-in is refused.

The Gateway receives the identity but does not use it as an instruction. The models and the packet do not receive it. A missing user number stays `null`. These observations belong to the October programs identified below.

---

# 🔄 The December release

The December release keeps the rule of server-set identity. Its files match their approved release. A line-by-line comparison with the R2 record remains separate work. The October fingerprints should not be used for December.

Any change to sign-in, the route, or the Gateway calls for another check. The proof does not need to change unless the rule changes. The comparison does need to change when the code changes. Both kinds of care matter.

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Gateway source | `a007f51d53b0c253260d3ca28413de00c2abd4c29ca62bde2adccda5423f5e1f` |
| Gateway release record | `1aaccf30781dc38f2ad10446bce30f3d9f8eb047a560e9b34de2cb94aa0b6f44` |
| Gateway release manifest | `213eeb4ab6511ff78d5c1df9791d46917e0c055342bc65e2ab054e4a75e5bcbc` |
| Server closing record | `79c7ceaf7549543e194176881b9b4b77c8766057c8f2d8f281d3f596502ffbb6` |
| Server closing manifest | `37b1811a20107c08a0d1eb11c9d0e10a69fcec3e8bc7589f203d9c006d3461f6` |

[R2 theorem registry](../../formal-verification/conversational-admission/theorem-registry.md) · [Model to source](../../formal-verification/conversational-admission/model-to-source.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/correspondence/conversational-admission/source-to-runtime.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
