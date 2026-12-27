<div align="center">

# ALLIS — Public Trust Key

### How programs check a signed approval

<br>

![Match](https://img.shields.io/badge/MATCH-PASS_AT_FINAL_SEAL-22c55e?style=for-the-badge)
![Private Key](https://img.shields.io/badge/PRIVATE_KEY-NOT_INCLUDED-7c3aed?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔑 What the record shows

A signed approval needs a trusted public key for checking. The fingerprint below identifies the key used in the DGM study. The NBB and worker copies match it at the final seal. Both programs therefore check signatures against the same key.

The public key can check a signature but cannot create one. The private signing key stays outside the programs and this repository. A valid signature confirms its signer and contents. The target, time, and purpose still need separate checks.

```mermaid
flowchart LR
    PRIV["🔐 PRIVATE SIGNING AUTHORITY<br/>external to runtime model"]:::private
    AUTH["🧾 AUTHORIZATION ENVELOPE<br/>structured bounded authority"]:::auth
    PUB["🔑 PINNED PUBLIC KEY<br/>SHA-256 4809a1af…"]:::public
    VER["✅ SIGNATURE VERIFICATION<br/>V_sig(a,K_pub)"]:::verify
    FULL["🛡️ FULL AUTHORIZATION<br/>V_auth = all required predicates"]:::full
    ACT["⚙️ GOVERNED APPLICATION<br/>only if all conditions succeed"]:::apply

    PRIV -->|"creates valid signature"| AUTH
    PUB -->|"verifies"| VER
    AUTH --> VER
    VER -->|"one required predicate"| FULL
    FULL --> ACT

    PUB -. "cannot sign" .-> PRIV
    VER -. "does not equal" .-> FULL

    classDef private fill:#ef4444,stroke:#991b1b,color:#ffffff,stroke-width:3px;
    classDef auth fill:#8b5cf6,stroke:#5b21b6,color:#ffffff,stroke-width:2px;
    classDef public fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:3px;
    classDef verify fill:#16a34a,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef full fill:#f59e0b,stroke:#92400e,color:#111827,stroke-width:2px;
    classDef apply fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:2px;
```

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Step 12 source commit | `20c8cbe175781c8a1c05d65c03977859ceca884a` |
| Public trust object | `4809a1af3dd8fad1767dc5a8a9d67aa763388a055e00ec818c15f9fe0321fbb5` |
| Step 12 final seal | `b00a954a924d3aa3490a5bcb8d4473da2b6885b8c41e116cf03545fee975c23b` |

[Controlled change evidence](README.md) · [Trust and authority](../../architecture/trust-and-authority/trust-and-authority-overview.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/evidence/governed-evolution/trust-anchor.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
