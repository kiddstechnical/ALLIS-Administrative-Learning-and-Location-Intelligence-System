<div align="center">

# ALLIS — Governance View

### Comparing the sealed rules with the rules in use

<br>

![Match](https://img.shields.io/badge/MATCH-PASS_AT_FINAL_SEAL-22c55e?style=for-the-badge)
![Match](https://img.shields.io/badge/MATCH-POINT_IN_TIME-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🧭 What the record shows

The governance record compares a sealed copy, a copy in use, and their fingerprints. The sealed copy preserves the rules chosen for the study. Its fingerprint appears below. The NBB program uses its own copy of those rules. At the final seal, the NBB copy matches.

A matching fingerprint shows the two copies are identical. It does not show the rules are wise, and the worker's copy is not tested here. Sealed copy, working copy, and matching fingerprint are the substance of this record.

```mermaid
flowchart LR
    GS["🧾 SEALED GOVERNANCE OBJECT<br/>G_S · SHA-256 26523c0b…"]:::sealed
    GN["🖥️ LIVE NBB GOVERNANCE VIEW<br/>G_N"]:::runtime
    CG["🔗 CORRESPONDENCE<br/>C_G = 1 · PASS"]:::pass
    T["🕒 FINAL SEAL<br/>point-in-time binding"]:::time

    A["🛡️ AUTHORIZATION ENVELOPE<br/>separate authority object"]:::authority
    W["🖥️ WORKER GOVERNANCE VIEW<br/>not established by this record"]:::bounded

    GS -->|"H(G_S)=H(G_N)"| GN --> CG --> T
    CG -. "does not create" .-> A
    CG -. "does not establish" .-> W

    classDef sealed fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:3px;
    classDef runtime fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef pass fill:#16a34a,stroke:#166534,color:#ffffff,stroke-width:3px;
    classDef time fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:2px;
    classDef authority fill:#facc15,stroke:#854d0e,color:#111827,stroke-width:2px;
    classDef bounded fill:#e5e7eb,stroke:#64748b,color:#374151,stroke-width:2px;
```

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Governance object | `26523c0bad40ff06a75c62a802f20195295534764dce45cfa6acdcdaecc3fcc2` |
| Step 12 source commit | `20c8cbe175781c8a1c05d65c03977859ceca884a` |
| Step 12 final seal | `b00a954a924d3aa3490a5bcb8d4473da2b6885b8c41e116cf03545fee975c23b` |

[Controlled change evidence](README.md) · [Trust key](trust-anchor.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/evidence/governed-evolution/governance-view.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
