<div align="center">

# signal-rattle

**Zero-hypothesis, zero-axiom symbolic security proof of the Signal Protocol (PQXDH + SPQR V1 + Triple Ratchet) in Anthropic's AnTT — with 6 machine-checked bug-injection disproofs.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Prover: AnTT](https://img.shields.io/badge/prover-Anthropic%20AnTT-6f42c1.svg)](https://github.com/anthropics/rattle)
[![antt check: 183/183](https://img.shields.io/badge/antt%20check-183%2F183%20admitted-brightgreen.svg)](verified-antt/src/Proofs.antt)
[![antt-core: passed](https://img.shields.io/badge/antt--core%20(slow%20kernel)-17%2F17%20passed-brightgreen.svg)](verified-antt/src/Proofs.antt)
[![Hypotheses: 0](https://img.shields.io/badge/external%20hypotheses-0-success.svg)](verified-antt/src/Proofs.antt)
[![Axioms: none](https://img.shields.io/badge/axioms-none-success.svg)](verified-antt/src/Proofs.antt)
[![Native Extensions: 0](https://img.shields.io/badge/native%20extensions-0-success.svg)](verified-antt/src/Proofs.antt)
[![Bug Injection: 6/6](https://img.shields.io/badge/bug%20injection%20disproofs-6%2F6%20proved-brightgreen.svg)](verified-antt/src/BugInjection.antt)
[![Scope: Symbolic Model](https://img.shields.io/badge/scope-Dolev--Yao%20symbolic-informational.svg)](TRUSTED_BASE.md)
[![Rattle .rt: Draft](https://img.shields.io/badge/rattle%20.rt%20scaffold-uncompiled%20draft-amber.svg)](src/lib.rt)

</div>

This repository formalizes the **symbolic security layer** of the Signal Protocol (**PQXDH + SPQR V1 + Triple Ratchet**) in **Anthropic's AnTT proof assistant** ([`anthropics/rattle`](https://github.com/anthropics/rattle)), modeled after the symbolic theorem suite of Google DeepMind's AlphaProof Code release ([`google-deepmind/code-verification`](https://github.com/google-deepmind/code-verification)).

- **`signal.Proofs.all_security_theorems_hold : AllSecurityTheorems`** — **0 external hypotheses, 0 axioms, 0 native extensions, 0 holes, 0 warnings** (rests on 342 items, verified by both `antt` and the Aeneas-verified `antt-core` slow kernel).
- **11 security theorems** including non-circular authentication/KCI, real KDF-chain forward secrecy, real epoch-healing PCS, and secret-plaintext AEAD confidentiality against an attacker who observes real network ciphertexts (`ak_net_ct`) and signatures (`ak_net_sig`).
- **6 machine-checked bug-injection disproofs** (`BugInjection.antt`) proving the specification catches real cryptographic bugs and that the security boundaries are tight.

> [!NOTE]
> **Honest scope:** This proves the **Dolev–Yao symbolic protocol model** in AnTT. It does **not** prove computational game-hopping bounds (like Google's `Computational/` layer / Theorem 2) or refine a compiled x86-64/AArch64 cryptographic binary (like Google's `libsignal-cli` ELF proof). The Rattle `.rt` crate (`src/lib.rt`, `specs/`, `lemmas/`, `proofs/`) is an uncompiled draft because bootstrapping the full Rattle compiler requires ~32 GiB RAM and 4–6 h on 12 cores.

---

## Brutal audit: what v2 fixed over v1

An adversarial audit of v1 uncovered **8 serious flaws**. All 8 were fixed and machine-checked in v2:

| v1 flaw (caught in audit) | v2 fix (verified in `antt-core`) |
| :--- | :--- |
| **`((tr : Trace) → ExposedOnlyKeys tr)` was provably false (`⊥`)** because `r_expose_rk` allowed arbitrary `Term`s | Restricted `r_expose_*` to actual protocol state values; **proved** `reachable_exposed_is_key_block` directly from `Reachable tr` |
| **`TraceDiscipline` record smuggled in freshness & binding assumptions** | Replaced with role-typed keys (`key_ik`, `key_spk`, `key_pq`, `key_opk`, `key_ek`, `key_kem_r`, `key_dhs`, `key_msg`) separated by `tag : ℕ` — **disjointness proved by construction** |
| **Circular `r_bob_done`** took `(alice_done ⊎ compromised_ik)` as a premise | Non-circular `r_bob_done` takes a real network signature `s : Term` with `verify_sig ... s ≡ true` and `AttackerKnows tr s`; auth & KCI follow from `sign_verify_sound` + `dy_secret_inv` |
| **`verify_sig` ignored the message `m`** | Fixed to `band (key_eq_b pk s) (term_eq_b msg m)`; proved `sign_verify_sound` + regression disproof `bug_wrong_msg_sig_rejected` |
| **`auth_payload` omitted the ML-KEM ciphertext** (caught by `meta_eq_of_auth`!) | Added `kem_ct (m_pqpk m) (m_kem_r m)` into `auth_payload`; proved full 9-field `HandshakeMeta` equality in `meta_eq_of_auth` |
| **No real KDF chain or secret plaintext** (`pub_const n` plaintext; single-step `ck`) | Added real `ck_at ck0 n` / `mk_at ck0 n` chain, real secret plaintext `secret (key_msg s e n)`, network rules `ak_net_sig`/`ak_net_ct`, and `message_confidentiality` (explicitly exposing the real nonce-uniqueness condition!) |
| **Zero bug-injection disproofs** | Added `BugInjection.antt` with **6 proved attack/regression theorems** |
| **Dead code & unused-import warnings** | Removed dead types/imports; **0 warnings, 0.82 s cold check** |

---

## Verified theorems (`antt-core` slow kernel)

Rechecked from a **fresh empty cache** (`antt check`: **183/183 declarations admitted, 0 rejected, 0 holes, 0 warnings, 9 `std` deps, 0.82 s**) with **`antt-core --show`**:

### Core protocol & crypto theorems

| Declaration | Statement summary | Verdict | Deps | Native | Axioms |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `signal.Crypto.dh_comm` | Constructive DH commutativity over typed `Key`s via `key_cmp` | `passed` | 43 | 0 | `none` |
| `signal.Crypto.kem_correct` | ML-KEM-1024 encap/decap round-trip | `passed` | 25 | 0 | `none` |
| `signal.Crypto.sign_verify_correct` | XEdDSA/Ed25519 signature verification completeness | `passed` | 27 | 0 | `none` |
| `signal.Crypto.sign_verify_sound` | `verify_sig pk msg s ≡ true → s ≡ sig pk msg` | `passed` | 33 | 0 | `none` |
| `signal.Crypto.term_eq_b_sound` | `term_eq_b a b ≡ true → a ≡ b` | `passed` | 29 | 0 | `none` |
| `signal.Crypto.aead_roundtrip` | AEAD decrypt-after-encrypt round-trip | `passed` | 29 | 0 | `none` |
| `signal.Crypto.pqxdh_key_agreement` | Alice & Bob derive identical `(rk, ck, pqr)` with/without OPK | `passed` | 56 | 0 | `none` |
| `signal.Proofs.reachable_exposed_is_key_block` | Every exposure event on a reachable trace exposes a real KDF key block | `passed` | 178 | 0 | `none` |
| `signal.Proofs.ck_chain_inv` | Knowing `ck_at ck0 n` requires exposing some `ck_at ck0 j` (`j ≤ n`) or knowing `ck0` | `passed` | 201 | 0 | `none` |
| **`signal.Proofs.all_security_theorems_hold`** | **`: AllSecurityTheorems` — zero external hypotheses, all 11 properties below** | **`passed`** | **342** | **0** | **`none`** |
| `signal.Proofs.sanity_honest_session` | Non-vacuity witness: real net sig + 2-msg KDF chain + epoch-1 compromise + epoch-2 ratchet | `passed` | 86 | 0 | `none` |

### The 11 properties inside `AllSecurityTheorems`

1. **`ForwardSecrecy`** — `mk_at ck0 n` stays secret even when future chain keys `ck_at ck0 m` (`m > n`) are exposed.
2. **`PostCompromiseSecurity`** — epoch `e > e_comp` recovers secrecy even after full device compromise of epoch `e_comp` (`exposed_dhs`, `exposed_rk`, `exposed_ck_s`).
3. **`MessageConfidentiality`** — secret plaintext `secret (key_msg s e n)` stays confidential despite `ak_net_ct` + `ak_aead_dec`, under explicit nonce uniqueness at `(s, e, n)`.
4. **`AliceInitiatorSecrecy`** (Bhargavan et al., Thm 7) — initiator handshake block secrecy up to exact compromise/exposure excuses.
5. **`BobResponderSecrecy`** (Bhargavan et al., Thm 9) — responder handshake block secrecy up to exact compromise/OPK/exposure excuses.
6. **`Authentication`** (Bhargavan et al., Thm 8) — non-circular; full 9-field `HandshakeMeta` agreement unless `ik_a` was compromised.
7. **`PeerAuthentication`** (Thm 1) — responder peer authentication.
8. **`HandshakeForwardSecrecy`** (Thm 1) — handshake secrecy even if `ik_a` and `ik_b` are compromised.
9. **`KCIResistance`** (Thm 1) — non-circular; authentication holds even when Bob's own `ik_b` is compromised.
10. **`SessionIndependence`** (Thm 1) — compromising other sessions' prekeys cannot leak the target session.
11. **`HNDLResistance`** (Thm 1) — holds **even when `broken_dh` occurs**, as long as ML-KEM-1024 and `pqpk` remain intact.

### Machine-checked bug-injection disproofs (`verified-antt/src/BugInjection.antt`)

| Theorem | What it proves | Verdict | Deps | Native | Axioms |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `bug_no_kem_breaks_hndl` | Classical X3DH (without ML-KEM) is broken under `broken_dh` | `passed` | 49 | 0 | `none` |
| `bug_no_sig_breaks_auth` | Dropping signature verification lets Bob accept a session Alice never started | `passed` | 71 | 0 | `none` |
| `bug_reused_dhs_breaks_pcs` | Reusing a compromised epoch's `dhs` leaks the next epoch's `mk` | `passed` | 42 | 0 | `none` |
| `bug_exposed_ck_at_n_breaks_fs` | Exposing `ck_at ck0 n` leaks `mk_at ck0 n` and `mk_at ck0 (suc n)` (tight bound!) | `passed` | 25 | 0 | `none` |
| `bug_all_bob_keys_comp_breaks_alice_pqxdh` | Compromising all of Bob's keys leaks Alice's `rk` despite secret `ek`/`kem_r` (necessary excuse!) | `passed` | 54 | 0 | `none` |
| `bug_wrong_msg_sig_rejected` | `verify_sig` rejects a signature created for a different payload (v1 regression test) | `passed` | 19 | 0 | `none` |

---

## Remaining real gaps (why this is still not Google's full `libsignal-cli` proof)

- **Symbolic vs computational:** No advantage bounds / game-hopping reductions (CDH, MLWE, PRF/HKDF, IND-CCA2, EUF-CMA).
- **Abstract protocol vs binary:** Proved over `Reachable` traces in AnTT, not over compiled x86-64/AArch64 machine code.
- **No replay/consume tracking for OPK single-use or full SPQR sparse state transitions** beyond `spqr_mix` and `exposed_spqr`.
- **Rattle `.rt` scaffold** (`src/lib.rt`, `specs/`, `lemmas/`, `proofs/`) is still uncompiled (requires ~32 GiB RAM / 4–6 h Rattle bootstrap).
- **Research preview toolchain:** Anthropic explicitly marks Rattle and AnTT as unmaintained and unaudited.

---

## Reproduce

```bash
# 1. Clone anthropics/rattle next to this repo and build AnTT + antt-core
git clone --depth 1 https://github.com/anthropics/rattle.git ../rattle
(cd ../rattle/antt && cargo build --release -p antt -p antt-core)

# 2. Check from a fresh empty cache (expects 183/183 admitted, 0 rejected, 0 holes, 0 warnings)
FRESH=$(mktemp -d)
ANTT_CACHE_DIR="$FRESH" ../rattle/antt/target/release/antt check verified-antt/src

# 3. Independently recheck with the Aeneas-verified slow kernel
../rattle/antt/target/release/antt-core --show signal.Proofs.all_security_theorems_hold "$FRESH"
../rattle/antt/target/release/antt-core --show signal.Proofs.sanity_honest_session "$FRESH"
../rattle/antt/target/release/antt-core --show signal.BugInjection.bug_no_kem_breaks_hndl "$FRESH"
```

*(Note: `verified-antt/antt-project.json` mounts `"std"` at `../../rattle/antt/lib`.)*

## References & License

- **Google DeepMind AlphaProof Code:** [`google-deepmind/code-verification`](https://github.com/google-deepmind/code-verification) (Apache-2.0)
- **Anthropic Rattle & AnTT:** [`anthropics/rattle`](https://github.com/anthropics/rattle) (Apache-2.0)
- **License:** [MIT](LICENSE) © 2026 Kotala Kishan Reddy.
