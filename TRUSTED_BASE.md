# Trusted Base & Explicit Assumptions (v2)

## 1. Verified AnTT Proof (`verified-antt/`)

**Status:**
- `antt check` (fresh empty cache): **183/183 declarations admitted, 0 rejected, 0 holes, 0 warnings** (9 `std` deps, 0.82 s).
- `antt-core --show` (Aeneas-verified slow kernel): **17/17 checked theorems and bug-injection disproofs `passed`** with `items that took an answer from native code: 0; axioms: none`.
- **Headline theorem type:**
  `"signal.Proofs.all_security_theorems_hold" : "signal.Security.AllSecurityTheorems"` — **zero external hypotheses**.

### What is NOT assumed in v2
- **No** `axioms` (no LEM, no choice, no custom axioms).
- **No** `native-extensions`.
- **No** `ExposedOnlyKeys` hypothesis (proved as `reachable_exposed_is_key_block`).
- **No** `TraceDiscipline` record (enforced by typed role-scoped keys `key_ik`..`key_msg`).
- **No** circular `(alice_done ⊎ compromised_ik)` premise in `r_bob_done` (verified via real `verify_sig` + `AttackerKnows tr s`).

### What IS still in the trusted base / model boundary
1. **Symbolic / Dolev–Yao idealization:**
   - Free term algebra over typed `Key`s (`dh_pair` ordered constructively by `key_cmp`).
   - One-way / domain-separated KDF constructors (`kdf_pqxdh_*`, `kdf_rk_*`, `kdf_ck_next`, `kdf_ck_mk`, `spqr_mix`).
   - Ideal AEAD (`aead_dec` succeeds iff exact key equality).
   - No computational advantage bounds (CDH, MLWE, PRF/HKDF, IND-CCA2, EUF-CMA).
2. **Protocol transition abstraction:**
   - `MessageConfidentiality` takes explicit nonce uniqueness at `(s, e, n)` (necessary in real cryptography — reusing `(s, e, n)` with a compromised key breaks confidentiality).
   - `r_msg_sent` models fresh `(s, e, l_id/p_id)` epoch DH pairs and secret plaintexts `secret (key_msg s e n)`, without modeling full SPQR sparse erasure schedules or OPK single-use consumption.
   - `Reachable` does not link to compiled x86-64/AArch64 machine code.
3. **AnTT toolchain:**
   - Relies on Anthropic's AnTT parser, elaborator, `antt-core` slow kernel wrapper, Rust toolchain, and `std` library (described by Anthropic as an unmaintained, unaudited research preview).

## 2. Uncompiled Rattle `.rt` Scaffold (`src/lib.rt`, `specs/`, `lemmas/`, `proofs/`)

**Status:** `UNVERIFIED DRAFT` — requires the full Rattle compiler bootstrap (~32 GiB RAM, 4–6 h on 12 cores). `BUILD.bazel` declares no `axioms`.
