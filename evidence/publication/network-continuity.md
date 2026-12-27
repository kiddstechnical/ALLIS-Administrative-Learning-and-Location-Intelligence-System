<div align="center">

# ALLIS — Network Check

### Reaching the public page at the recorded date

<br>

![Final Check](https://img.shields.io/badge/FINAL_CHECK-PASS-22c55e?style=for-the-badge)
![Result](https://img.shields.io/badge/RESULT-POINT_IN_TIME-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 📡 What the record shows

The check follows the public path from the address lookup to the page. The address resolves, the file responds, and the evidence page responds. The public file has the expected name and fingerprint. The direct and public copies match.

One earlier attempt met a delay in the address lookup. The local service remained healthy during the delay. The final check passes without a repair to the system. The result describes its recorded time and does not promise constant service.

| Check | Result |
|---|---|
| Address lookup | Pass |
| Public file | HTTP 200 |
| Evidence page | HTTP 200 |
| Direct and public copies | Match |
| Repair needed | No |

```mermaid
flowchart TB
    A["🌐 DNS resolves"]:::dns

    B["📦 Publication endpoint<br/>curl RC 0 · HTTP 200<br/>expected ID + hashes"]:::pub
    C["🔎 GUI /evidence<br/>curl RC 0 · HTTP 200"]:::gui

    D["✅ PUBLIC_CONTINUITY_ATTEMPT_RESULT=PASS"]:::pass

    A --> B
    A --> C
    B --> D
    C --> D

    classDef dns fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef pub fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:2px;
    classDef gui fill:#f0abfc,stroke:#c026d3,color:#701a75,stroke-width:2px;
    classDef pass fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:3px;
```

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Publication file | `d6ab63522f9080fae440578ebbb6ed42140595155c9a30253f5b8eeeef8009b7` |
| Publication payload | `04ebb5bc1f97cbf56b8722fea9bcc7e7303cac2f5b467510d7a821d84d4a3c3c` |

[Publication evidence](README.md) · [Fail-closed guide](../../architecture/fail-closed-semantics.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/evidence/publication/network-continuity.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
