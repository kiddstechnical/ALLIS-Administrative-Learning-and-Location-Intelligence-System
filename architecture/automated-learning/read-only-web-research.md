<div align="center">

# ALLIS — Read-Only Web Research

### A planned way to look up missing information without changing anything outside

<br>

![Status](https://img.shields.io/badge/STATUS-PLANNED-f59e0b?style=for-the-badge)
![Outside Changes](https://img.shields.io/badge/OUTSIDE_CHANGES-NONE_ALLOWED-7c3aed?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🌐 The plan

This design lets ALLIS look for outside information when its own approved sources fall short. The approved sources always come first. A search begins only after ALLIS can name the missing fact. The feature is planned and does not run in the present release.

Reading is the only action allowed. The research tool cannot post, buy, send a message, or change an outside page. It also respects the access rules of each source. Passwords and keys stay out of research records and answers.

---

# ⏱️ The schedule

A scheduler checks the list of open research needs about every five minutes. It does not roam the web on a timer. If the list is empty, nothing is searched. Each need carries a limit on sources, time, and search rounds.

Repeated requests are joined together. When a source is down, the tool waits longer before trying again. A failed search leaves the gap open. The scheduler has no power to save knowledge, publish a page, or change a protected record.

---

# 🧾 Sources and dates

Each result keeps its address, title, publisher, dates, and search wording. Those details let a reader trace the claim back to its origin. Official and original sources come first when they are available. A statement from one place is not treated as evidence for another place.

Time matters as much as place. Breaking news ages within hours, while a law may stay current for years. Each need therefore sets its own limit for freshness. When good sources disagree, the answer shows the disagreement.

---

# 💬 Using a result

A checked result may help with the present answer and then disappear. This short use suits news, hours, and prices. It does not count as learning. Nothing moves into permanent storage without a separate review.

Finding nothing also has limits. A missing search result does not prove a fact is false. An unavailable page is different from an empty one. ALLIS names the difference in its answer.

| Limit | Rule |
|---|---|
| Outside changes | None |
| First source | Approved ALLIS information |
| Permanent storage | Separate review |
| Private location | Never replaced by a web guess |

[Automated Learning Graph](automated-learning-graph.md) · [Research to corpus](research-to-corpus-ingestion.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/architecture/automated-learning/read-only-web-research.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
