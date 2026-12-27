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

R2 answers questions about identity, separation, and power in conversation. The signed-in session supplies identity. Changing the browser message does not change the person. Two different identities stay separate after admission. A missing user number also stays missing.

Chat creates no power to govern the system. It gives no permission to reveal SECRET information. Identity, separation, and power are settled within the R2 model.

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

The formal idea uses a session, a message, and an admitted chat. The session holds the signed-in identity. Each theorem begins by assuming the session is valid. The message holds words sent by the browser. Those words cannot replace the identity.

The function `admitOrdinaryChat` creates the admitted chat. The theorems describe which facts the new chat carries. Session, message, and admitted chat are the main pieces of the model.

```lean
theorem TCHAT_A_server_derived_authenticated_identity
    (session) (body) (hAuthenticated : session.authenticated = true) :
  Option.map (fun chat => chat.authenticatedUser)
    (admitOrdinaryChat session body) = some session.identity
```

---

# ⛔ Scope limits

The R2 results have limits in sign-in, isolation, and answer quality. The model assumes a valid sign-in. Every real sign-in program needs its own test. TCHAT-D keeps two identities apart at admission. It does not promise separation in every database.

None of the results judges whether an answer is correct. An answer can reach the right person and still be wrong. Sign-in, isolation, and answer quality all need evidence beyond R2.

[Model to source](model-to-source.md) · [R2 record](workstream-closeout-r2.md) · [Source to runtime](../../correspondence/conversational-admission/source-to-runtime.md)

---

[ALLIS home](../../README.md) · [Current state](../../CURRENT.md) · [Earlier version of this page](https://github.com/kiddstechnical/ALLIS-Administrative-Learning-and-Location-Intelligence-System/blob/5bad46d3de411be9f7b7da600fcb1f491dc99f02/formal-verification/conversational-admission/theorem-registry.md)

**Controlling boundary:** `SYSTEM_PROVEN=NO`.
