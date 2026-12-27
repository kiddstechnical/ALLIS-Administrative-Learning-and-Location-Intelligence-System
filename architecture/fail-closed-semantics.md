<div align="center">

# ALLIS — Fail-Closed Guide

### What each stopping state means

<br>

![Missing Approval](https://img.shields.io/badge/MISSING_APPROVAL-IS_NOT_PERMISSION-7c3aed?style=for-the-badge)
![Reasons](https://img.shields.io/badge/REASONS-STAY_VISIBLE-0ea5e9?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🚦 Stopping safely

Fail closed means a system stops when it lacks what it needs to continue safely. ALLIS applies this idea to privacy, change, publication, and conversation. A missing approval never becomes permission. The system also explains why it stopped, within the limits of privacy.

One word such as "failed" hides too much. A locked door, an empty room, and a washed-out road all stop a traveler for different reasons. ALLIS uses a separate label for each kind of stop. The labels help people choose the right repair.

| State | Meaning |
|---|---|
| ⛔ `BLOCKED / DENIED` | A rule prohibits the request |
| 🔒 `WITHHELD / NOT_AUTHORIZED` | The person, purpose, or action lacks approval |
| 📴 `UNAVAILABLE` | A needed service or record cannot be reached |
| ⏱️ `TIMED_OUT` | The work passed its deadline |
| 🟡 `GOVERNED_DEGRADED` | An approved smaller service continues |
| ❓ `UNRESOLVED` | Evidence or approval is still under review |
| ➖ `NOT_APPLICABLE` | The step does not belong to this request |
| 📭 `PASS_EMPTY` | The waiting area is valid and empty |
| 🟣 `CLAIMED` | Work has begun and still needs a final result |

```mermaid
flowchart TD
    A["🧩 Governed lane / transition evaluated"]:::start
    B{"Does this lane apply?"}:::q
    N["➖ NOT_APPLICABLE"]:::na

    C{"Required authority<br/>present and valid?"}:::q
    W["🔒 WITHHELD / NOT_AUTHORIZED"]:::withheld

    D{"Controlling policy<br/>affirmatively denies?"}:::q
    X["⛔ BLOCKED / DENIED"]:::blocked

    E{"Required dependency / state<br/>available?"}:::q
    U["📴 UNAVAILABLE"]:::unavailable

    F{"Deadline exceeded?"}:::q
    T["⏱️ TIMED_OUT"]:::timeout

    G{"May an explicitly bounded<br/>reduced mode continue?"}:::q
    H["🟡 GOVERNED_DEGRADED"]:::degraded

    I{"Required evidence / adjudication<br/>complete?"}:::q
    R["❓ UNRESOLVED"]:::unresolved

    J["✅ COMPLETE / PERMITTED"]:::complete

    A --> B
    B -- "No" --> N
    B -- "Yes" --> C

    C -- "No" --> W
    C -- "Yes" --> D

    D -- "Yes" --> X
    D -- "No" --> E

    E -- "No" --> U
    E -- "Yes / attempt" --> F

    F -- "Yes" --> T
    F -- "No" --> I

    U --> G
    T --> G
    G -- "Yes, policy permits bounded continuation" --> H
    G -- "No" --> R

    I -- "No" --> R
    I -- "Yes" --> J

    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:3px;
    classDef q fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef na fill:#f1f5f9,stroke:#64748b,color:#334155,stroke-width:2px;
    classDef withheld fill:#f9a8d4,stroke:#db2777,color:#831843,stroke-width:2px;
    classDef blocked fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef unavailable fill:#cbd5e1,stroke:#475569,color:#0f172a,stroke-width:2px;
    classDef timeout fill:#fed7aa,stroke:#ea580c,color:#7c2d12,stroke-width:2px;
    classDef degraded fill:#fef08a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef unresolved fill:#ddd6fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef complete fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:3px;
```

---

# 🔎 Similar states with different meanings

Withheld and unavailable are easy to confuse. Withheld means approval is missing, while unavailable means a service cannot be reached. Saying "withheld" also does not confirm a record exists. ALLIS shares only as much detail as privacy allows.

Reduced service calls for its own approval. The system may answer without private memory when policy allows it. It may not skip the privacy rule and use the memory anyway. A smaller answer should say what is missing.

```mermaid
flowchart TD
    A["👤 Person-linked state may exist"]:::private
    B{"Verified subject / actor<br/>relationship established?"}:::q
    C["🔒 NOT_AUTHORIZED<br/>no private query"]:::auth
    D{"Consent / disclosure<br/>permits this use?"}:::q
    E["🔒 WITHHELD<br/>no private derivative"]:::withheld
    F{"Recipient + purpose + scope<br/>permitted?"}:::q
    G["🔒 NOT_AUTHORIZED"]:::auth
    H["✅ Bounded private derivative<br/>recipient-specific"]:::complete

    A --> B
    B -- "No" --> C
    B -- "Yes" --> D
    D -- "No" --> E
    D -- "Yes" --> F
    F -- "No" --> G
    F -- "Yes" --> H

    classDef private fill:#f9a8d4,stroke:#db2777,color:#831843,stroke-width:2px;
    classDef q fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef auth fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef withheld fill:#fbcfe8,stroke:#db2777,color:#831843,stroke-width:2px;
    classDef complete fill:#bbf7d0,stroke:#16a34a,color:#14532d,stroke-width:3px;
```

---

# 🔐 Two tested examples

Two DGM rules show the idea in practice. An invalid signature leads to no publication, no spent approval, and no receipt. An empty work area leads to no claim and no change. Lean checks both rules, and separate records describe matching observations.

A third result adds a warning. Claimed work does not always reach a final state, because the final step can fail. ALLIS therefore treats claimed work as unfinished until someone resolves it. DGM is halted in the running release, so these examples explain the design rather than daily activity.

```mermaid
flowchart TD
    A["📥 Incoming"] -->|"worker claims"| B["🟣 CLAIMED"]
    B -->|"finish succeeds"| C["✅ COMPLETED"]
    B -->|"controlled rejection"| D["⛔ REJECTED"]
    B -->|"terminalization fails"| E["⚠️ CLAIMED<br/>recovery required"]

    E --> F["🔧 Recovery / reconciliation"]
    F -->|"later governed terminalization"| C
    F -->|"later governed rejection"| D
    F -->|"not yet resolved"| E

    classDef default stroke-width:2px;
    style A fill:#dbeafe,stroke:#2563eb,color:#172554
    style B fill:#ddd6fe,stroke:#7c3aed,color:#3b0764
    style C fill:#bbf7d0,stroke:#16a34a,color:#14532d
    style D fill:#fecaca,stroke:#dc2626,color:#7f1d1d
    style E fill:#fde68a,stroke:#ca8a04,color:#713f12
    style F fill:#fed7aa,stroke:#ea580c,color:#7c2d12
```

---

# 🧭 Choosing a label

The best label is the narrowest one supported by evidence. A known deadline problem is timed out rather than simply unavailable. Missing evidence is never success. A step outside the request is not a failure.

The same discipline applies to writing. A tested feature should not be called proven. A proof without a matching observation should not be called verified in operation. Uncertainty deserves a plain label in public pages too.

```mermaid
flowchart LR
    A["🛡️ Authority plane"]:::a
    B["🧩 Transition evaluated"]:::b
    C["✅ Complete / permitted"]:::ok
    D["⛔ Blocked"]:::no
    E["🔒 Withheld / not authorized"]:::no
    F["📴 Unavailable"]:::no
    G["🟡 Governed degraded"]:::warn
    H["❓ Unresolved"]:::warn
    I["➖ Not applicable"]:::neutral

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> H
    B --> I

    classDef a fill:#7c3aed,stroke:#4c1d95,color:#ffffff,stroke-width:3px;
    classDef b fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef ok fill:#22c55e,stroke:#166534,color:#ffffff,stroke-width:2px;
    classDef no fill:#fecaca,stroke:#dc2626,color:#7f1d1d,stroke-width:2px;
    classDef warn fill:#fde68a,stroke:#ca8a04,color:#713f12,stroke-width:2px;
    classDef neutral fill:#f1f5f9,stroke:#64748b,color:#334155,stroke-width:2px;
```

[Authority planes](authority-planes.md) · [H_people boundary](private-state/h-people-boundary.md) · [Counterexample registry](../formal-verification/authorized-adoption/counterexample-registry.md)

---

[ALLIS home](../README.md) · [Current state](../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/fail-closed-semantics.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
