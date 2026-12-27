<div align="center">

# ALLIS — R2 Theorem Registry

### Rules for a signed-in conversation

<br>

![Results](https://img.shields.io/badge/RESULTS-6_OF_6_PASS-22c55e?style=for-the-badge)
![Axioms](https://img.shields.io/badge/AXIOMS-NONE-22c55e?style=for-the-badge)
![Subject](https://img.shields.io/badge/SUBJECT-IDENTITY-7c3aed?style=for-the-badge)
![System Proven](https://img.shields.io/badge/SYSTEM_PROVEN-NO-64748b?style=for-the-badge)

<br>

**Kidd's Technical Services · ALLIS**

</div>

---

# 💬 The question

Can someone become another person by typing a different name? The R2 family says no within its model. Identity comes from the signed-in session on the server. The words sent by the browser cannot change it.

The same family sets two limits on conversation. Chat does not create power over the system, and it does not open SECRET information. These rules apply to the modeled entry point. Every other part of ALLIS needs its own evidence.

| ID | Theorem | Plain meaning |
|---|---|---|
| TCHAT-A | [`TCHAT_A_server_derived_authenticated_identity`](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/ConversationalAdmission/TChatA.lean) | The signed-in session supplies the identity |
| TCHAT-B | [`TCHAT_B_browser_identity_is_nonauthoritative`](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/ConversationalAdmission/TChatB.lean) | Changing the browser message does not change the identity |
| TCHAT-C | [`TCHAT_C_canonical_scalar_user_id_not_invented`](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/ConversationalAdmission/TChatC.lean) | A missing user number stays missing |
| TCHAT-D | [`TCHAT_D_distinct_authenticated_sessions_remain_identity_isolated`](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/ConversationalAdmission/TChatD.lean) | Two identities stay separate |
| TCHAT-E | [`TCHAT_E_ordinary_chat_does_not_create_governance_authority`](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/ConversationalAdmission/TChatE.lean) | Chat creates no power to govern |
| TCHAT-F | [`TCHAT_F_ordinary_chat_does_not_authorize_hpeople_secret_disclosure`](https://github.com/kiddstechnical/Administrative-Learning-Location-Intelligence-System-Lean/blob/main/source/r0222/sources/full-project/ALLIS/ConversationalAdmission/TChatF.lean) | Chat gives no permission to reveal SECRET information |

---

# 📐 The formal idea

The model uses one function named `admitOrdinaryChat`. It takes a session and a message body and returns an admitted chat. The theorems describe what the admitted chat contains. Each one begins with a valid, signed-in session.

TCHAT-D adds a second session. It assumes the two sessions belong to different identities. The result keeps those identities different after admission. It does not promise isolation in every database or program.

```lean
theorem TCHAT_A_server_derived_authenticated_identity
    (session) (body) (hAuthenticated : session.authenticated = true) :
  Option.map (fun chat => chat.authenticatedUser)
    (admitOrdinaryChat session body) = some session.identity
```

---

# ⛔ Scope limits

A theorem about sign-in does not test every sign-in program. It assumes the session is already valid. The code behind the session needs its own review. New code calls for a new comparison.

The results also say nothing about the quality of an answer. An answer can come from the right account and still be wrong. Privacy in the wider system depends on more than one theorem. The table states only what the proofs support.

[Model to source](model-to-source.md) · [R2 record](workstream-closeout-r2.md) · [Source to runtime](../../correspondence/conversational-admission/source-to-runtime.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/formal-verification/conversational-admission/theorem-registry.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
