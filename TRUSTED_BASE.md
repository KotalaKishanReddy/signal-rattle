# Trusted Base & Explicit Assumptions

This document mirrors the spirit of `Computational/docs/TRUSTED_BASE.md` in [`google-deepmind/code-verification`](https://github.com/google-deepmind/code-verification) by auditing every assumption, idealization, and remaining gap across both parts of this repository.

## 1. Verified AnTT Symbolic Proof (`verified-antt/`)

**Status:** Verified with `antt check` (109/109 declarations admitted, 0 rejected, 0 holes) and independently rechecked with the Aeneas-verified `antt-core` slow kernel (`items that took an answer from native code: 0; axioms: none; passed`).

### Zero hidden axioms
- `verified-antt/antt-project.json` enables **no** `native-extensions` and **no** axioms (no LEM, no choice, no custom axioms).
- `dh_comm` is proved constructively via `std.Nat.min_comm` and `std.Nat.max_comm`.
- `kem_correct`, `sign_verify_correct`, and `aead_roundtrip` are proved constructively over the term algebra.

### Explicit hypotheses in theorem signatures
1. **`((tr : Trace) → ExposedOnlyKeys tr)`** (parameter of `all_model_security_queries_hold`):
   Direct `exposed_*` events only expose KDF/ratchet key blocks (`kdf_pqxdh_*`, `kdf_rk_*`, `kdf_ck_mk`, etc.), never raw private scalars (`secret`), raw `dh_sec` / `kem_ss`, or `aead_enc` ciphertexts wrapping secret keys.
2. **`TraceDiscipline tr`** (explicit record parameter of the secrecy and ratchet theorems):
   - Unique `(role, owner)` key assignment (`comp_ik_only`, `comp_spk_only`, `comp_pqspk_only`, `comp_opk_only`).
   - Fresh uncompromised ephemeral keys (`fresh_ek`, `fresh_kem_r`, `fresh_ratchet_dhs`).
   - Exposure linkage (`exposed_block_bound`, `exposed_msg_bound`).
   - Registered prekey presence (`registered_keys`).
   *(In Google's full DyLean model, these invariants are proved from a concrete fresh-key allocator in `Symbolic/Specifications/Model/Instance.lean`.)*
3. **Symbolic / Dolev–Yao idealization:**
   Assumes perfect cryptography over the free term algebra (`dh_sec` canonicalized by `min`/`max`, injective domain-separated KDFs, ideal AEAD). Does **not** prove computational indistinguishability bounds (like Google's `Computational/` layer).
4. **Non-vacuity:**
   `signal.Proofs.sanity_honest_session` exhibits a concrete reachable honest trace proving `Reachable` is inhabited.

## 2. Uncompiled Rattle `.rt` Scaffold (`src/lib.rt`, `specs/`, `lemmas/`, `proofs/`)

**Status:** `UNVERIFIED DRAFT` — requires bootstrapping the full Rattle compiler (`./bootstrap.sh`: ~32 GiB RAM, 4–6 hours on 12 cores). `BUILD.bazel` intentionally declares **no** `axioms = [...]`.

## 3. Protocol-level & tooling limits

- Security always depends on underlying hardness assumptions (CDH/GDH for X25519, MLWE for ML-KEM-1024, PRF/HKDF, AEAD, XEdDSA).
- Post-compromise security only heals after an uncompromised ratchet round-trip with fresh entropy.
- Permanent device compromise or broken RNG breaks confidentiality regardless of formal verification.
- Anthropic describes both Rattle and AnTT as unmaintained, unaudited research previews.
