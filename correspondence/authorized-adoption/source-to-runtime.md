<div align="center">

# ALLIS — R1 Source to Runtime

### Comparing eleven files with two running programs

<br>

![Nbb](https://img.shields.io/badge/NBB-11_OF_11-22c55e?style=for-the-badge)
![Worker](https://img.shields.io/badge/WORKER-11_OF_11-22c55e?style=for-the-badge)
![Match](https://img.shields.io/badge/MATCH-POINT_IN_TIME-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🖥️ The match

This record compares two programs, observes two behaviors, and leaves one behavior open. The NBB checks approvals, and the worker handles approved tasks. Both programs match all eleven source files at the recorded date. Observers see a bad approval refused. They also see an empty work area stay unchanged.

No one observes a successful real change. Matching files alone cannot fill the gap. Two programs, two behaviors, and one open question define the match.

```mermaid
flowchart LR
    S["💻 SEALED PRODUCTION SOURCE<br/>20c8cbe1… · 11 governed files"]:::source
    N["🖥️ LIVE NBB RUNTIME<br/>11 / 11 PASS"]:::runtime
    W["🖥️ LIVE WORKER RUNTIME<br/>11 / 11 PASS"]:::runtime
    T["🕒 STEP-12 FINAL SEAL<br/>POINT_IN_TIME_BINDING"]:::time
    F["🔄 CHANGED FUTURE RUNTIME<br/>requires revalidation"]:::future

    S -->|"C_SR(S,R_N)=1"| N
    S -->|"C_SR(S,R_W)=1"| W
    N --> T
    W --> T
    T -. "does not bind automatically" .-> F

    classDef source fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:3px;
    classDef runtime fill:#16a34a,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef time fill:#f97316,stroke:#9a3412,color:#ffffff,stroke-width:3px;
    classDef future fill:#e5e7eb,stroke:#64748b,color:#374151,stroke-width:2px;
```

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Step 12 source commit | `20c8cbe175781c8a1c05d65c03977859ceca884a` |
| Step 12 final seal | `b00a954a924d3aa3490a5bcb8d4473da2b6885b8c41e116cf03545fee975c23b` |
| Public trust object | `4809a1af3dd8fad1767dc5a8a9d67aa763388a055e00ec818c15f9fe0321fbb5` |
| Governance object | `26523c0bad40ff06a75c62a802f20195295534764dce45cfa6acdcdaecc3fcc2` |
| Step 12 source tree | `8d0840f076e84b4033ff398f602fb81a6d6e29f2` |
| NBB container | `851a55dbbd78ea36c711099df39a1e975884bfbc22d26bd916827f2e64cebe48` |
| Worker container | `abcda93ad26be00c6d987f14abddd887147caa7785b9c8c9810981fa17a8371d` |

[DGM match review](../../acceptance/closeout/post-a8-dgm-correspondence-close.md) · [R1 theorem registry](../../formal-verification/authorized-adoption/theorem-registry.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/correspondence/authorized-adoption/source-to-runtime.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
