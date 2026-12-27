<div align="center">

# ALLIS — Record to Public Page

### Following one approved file to its reader

<br>

![Copies](https://img.shields.io/badge/COPIES-MATCH-22c55e?style=for-the-badge)
![Public Route](https://img.shields.io/badge/PUBLIC_ROUTE-READ_ONLY-7c3aed?style=for-the-badge)
![Match](https://img.shields.io/badge/MATCH-POINT_IN_TIME-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🌐 The path

A record reaches the public through a fixed file, an approved route, and a read-only page. The approved record becomes a file with its own name. A fingerprint identifies the exact contents. A small local service reads the file. The approved web route carries it outward.

The page can show the file but cannot change it. The direct and public copies match at the recorded date. Fixed file, approved route, and read-only page complete the journey.

```mermaid
flowchart LR
    Q["✅ Qualified ALLIS state<br/>identifiable source/state"]:::qualified
    B["🛡️ Governed publication boundary<br/>authority + eligibility"]:::boundary
    P["📦 Immutable publication<br/>allis-publication-step6-retention-v2<br/>SHA d6ab6352…"]:::publication
    D["🔒 Direct loopback GET<br/>127.0.0.1:8096<br/>HTTP 200"]:::direct
    R["🚦 Authorized public route<br/>Caddy"]:::route
    H["🌐 Public HTTPS publication<br/>HTTP 200<br/>SHA d6ab6352…"]:::http
    G["🔎 Evidence & Governance Portal<br/>/evidence · HTTP 200<br/>build 5By6R3…"]:::gui

    Q --> B --> P --> D --> R --> H --> G

    classDef qualified fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef boundary fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef publication fill:#14b8a6,stroke:#115e59,color:#ffffff,stroke-width:3px;
    classDef direct fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef route fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef http fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:2px;
    classDef gui fill:#f0abfc,stroke:#c026d3,color:#701a75,stroke-width:2px;
```

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Publication file | `d6ab63522f9080fae440578ebbb6ed42140595155c9a30253f5b8eeeef8009b7` |
| Publication payload | `04ebb5bc1f97cbf56b8722fea9bcc7e7303cac2f5b467510d7a821d84d4a3c3c` |

[Publication record](../../acceptance/closeout/publication-step17-close.md) · [Publication evidence](../../evidence/publication/README.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/correspondence/publication/source-to-publication-to-http-to-gui.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
