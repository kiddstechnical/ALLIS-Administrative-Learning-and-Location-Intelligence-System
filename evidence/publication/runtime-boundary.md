<div align="center">

# ALLIS — Publication Service Boundary

### Keeping the public side read-only

<br>

![Public Changes](https://img.shields.io/badge/PUBLIC_CHANGES-NOT_ALLOWED-7c3aed?style=for-the-badge)
![Local Service](https://img.shields.io/badge/LOCAL_SERVICE-ISOLATED-22c55e?style=for-the-badge)
![Result](https://img.shields.io/badge/RESULT-POINT_IN_TIME-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔒 What the record shows

The publication service reads one store of approved files. It cannot change those files or reach the private ALLIS records. The service listens only inside its own computer. An approved web route carries the finished file outward.

Tests also check attempts to change the store from the public side. Those attempts do not succeed. The service restarts with the same file, and a recovery test passes. These results describe the recorded service and date.

| Question | Result |
|---|---|
| Can a visitor change the file? | No |
| Can the service change ALLIS? | No |
| Is the service open to the wider network directly? | No |
| Does the page have open access to ALLIS? | No |
| Does a restart keep the file? | Yes |
| Does recovery work in the test? | Yes |

```mermaid
flowchart TB
    H["🌐 Public publication route"]:::route
    G["GET<br/>read governed publication"]:::allowed

    P["POST"]:::blocked
    U["PUT"]:::blocked
    D["DELETE"]:::blocked
    A["PATCH"]:::blocked
    M["Mutation into ALLIS"]:::blocked

    H --> G
    H -. "no public mutation path" .-> P
    H -. "no public mutation path" .-> U
    H -. "no public mutation path" .-> D
    H -. "no public mutation path" .-> A
    H -. "no public mutation path" .-> M

    classDef route fill:#0ea5e9,stroke:#075985,color:#ffffff,stroke-width:3px;
    classDef allowed fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:2px;
    classDef blocked fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
```

[Publication evidence](README.md) · [Authority planes](../../architecture/authority-planes.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/evidence/publication/runtime-boundary.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
