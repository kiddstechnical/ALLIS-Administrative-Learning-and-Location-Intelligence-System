<div align="center">

# ALLIS — R2 Model to Source

### Matching the identity rules with the code

<br>

![Rules Mapped](https://img.shields.io/badge/RULES_MAPPED-6-7c3aed?style=for-the-badge)
![Match](https://img.shields.io/badge/MATCH-POINT_IN_TIME-f59e0b?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 🔗 Why a match matters

A match between rules and code depends on the right files, the right version, and a fresh review. The files cover the browser page, the chat route, the sign-in module, and the Gateway. Each rule has a place in them. The fingerprints identify the reviewed October version. They do not identify every December file.

Changed code needs another comparison. A sound proof cannot reveal a changed file. Files, version, and review keep the match reliable.

| Rule | Code reviewed | Match |
|---|---|---|
| TCHAT-A | `lib/server-auth.js` and `/api/chat` | The server sets `authenticated_user` |
| TCHAT-B | `ConversationClient.jsx` and `/api/chat` | The browser sends words, not identity |
| TCHAT-C | `user_id` | The value stays `null` when no number exists |
| TCHAT-D | Sign-in session and Gateway message | Each request carries its own identity |
| TCHAT-E | `process_unified` | Identity gives no power to govern |
| TCHAT-F | Conversation route | No SECRET lookup takes place |

---

# 🧭 Two separate paths

The message, the identity, and the packet each follow their own path. The message begins in the browser and reaches the models. It carries the person's words. The identity begins on the server and stops at the Gateway. The Gateway does not read it as an instruction.

The packet carries approved context for reasoning. It does not contain the person's identity. Separate paths for message, identity, and packet prevent one from changing another.

---

# 🔎 Identities

| Record | Fingerprint or commit |
|---|---|
| Frontend release record | `48156cf5595ea93093439c9d199d91e60d1236603b971d4b4938fc0cbb3a2cb6` |
| Frontend release manifest | `40f79d6ce944ce7be096fe4d3ccc286457ed3d0de72f65203bfb9b1fb747c95d` |
| Gateway source | `a007f51d53b0c253260d3ca28413de00c2abd4c29ca62bde2adccda5423f5e1f` |
| Gateway image | `f2ee4e106373a321f65ab2eef00cf7d3b09cf1bdcf61bfb44ed79ec977f6444b` |
| Gateway container | `6056e7c7848af2e676bbc53c6c909e3844bdec2f1c5a5832b7599e237bce3481` |

[R2 theorem registry](theorem-registry.md) · [Source to runtime](../../correspondence/conversational-admission/source-to-runtime.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/formal-verification/conversational-admission/model-to-source.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
