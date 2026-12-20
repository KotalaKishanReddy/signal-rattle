<div align="center">

# signal-rattle

**Machine-checked symbolic security proof of the Signal Protocol (PQXDH + SPQR V1 + Triple Ratchet) in Anthropic's AnTT, plus a Rattle crate scaffold.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Prover: AnTT](https://img.shields.io/badge/prover-Anthropic%20AnTT-6f42c1.svg)](https://github.com/anthropics/rattle)
[![antt check: 109/109](https://img.shields.io/badge/antt%20check-109%2F109%20admitted-brightgreen.svg)](verified-antt/src/Proofs.antt)
[![antt-core: passed](https://img.shields.io/badge/antt--core%20(slow%20kernel)-passed-brightgreen.svg)](verified-antt/src/Proofs.antt)
[![Axioms: none](https://img.shields.io/badge/axioms-none-success.svg)](verified-antt/src/Proofs.antt)
[![Native Extensions: 0](https://img.shields.io/badge/native%20extensions-0-success.svg)](verified-antt/src/Proofs.antt)
[![Holes: 0](https://img.shields.io/badge/holes-0-success.svg)](verified-antt/src/Proofs.antt)
[![Scope: Symbolic Model](https://img.shields.io/badge/scope-Dolev--Yao%20symbolic-informational.svg)](TRUSTED_BASE.md)
[![Rattle .rt: Draft](https://img.shields.io/badge/rattle%20.rt%20scaffold-uncompiled%20draft-amber.svg)](src/lib.rt)

</div>

This repository ports the **symbolic security layer** of Google DeepMind's AlphaProof Code Signal verification release ([`google-deepmind/code-verification`](https://github.com/google-deepmind/code-verification), `Symbolic/Specifications/Security/{Queries,Model}.lean`) into **Anthropic's AnTT proof assistant** ([`anthropics/rattle`](https://github.com/anthropics/rattle)) — with **zero axioms, zero native extensions, zero holes, and zero warnings** — and rechecks the headline theorems with **`antt-core`**, Anthropic's Aeneas-verified slow kernel.

> [!NOTE]
> **Research status:** Anthropic explicitly describes Rattle and AnTT as unmaintained, unaudited research previews. This repository proves the **symbolic (Dolev–Yao) protocol model**, not a compiled x86-64/AArch64 binary or computational game-hopping bounds.

---

## Why this helps

- **Independent proof assistant & kernel:** Translates the core Signal symbolic security statements from Lean 4 into predicative Cartesian cubical type theory (**AnTT**), checked independently by both `antt` and the Aeneas-verified `antt-core` kernel.
- **Zero-axiom, constructive DH agreement:** Models canonical unordered Diffie–Hellman shared secrets (`dh_pair a b = dh_sec (min a b) (max a b)`), proving `dh_comm` via `min_comm` / `max_comm` and full PQXDH key agreement without adding any cryptographic axioms.
- **Fast local iteration (~0.4 s cold check):** Checks all 5 modules (109 declarations + 9 `std` dependencies) in under half a second from an empty cache, making it easy to inspect, extend, or test protocol variants.
- **Explicit, auditable trust boundary:** Every hypothesis (`ExposedOnlyKeys`, `TraceDiscipline`) sits directly in theorem signatures and [TRUSTED_BASE.md](TRUSTED_BASE.md), never hidden in global axioms.
- **Ready bridge to Rattle:** Includes a standalone Rattle crate scaffold (`MODULE.bazel`, `BUILD.bazel`, `specs/`, `lemmas/`, `proofs/`, `src/lib.rt`) ready for a 32 GiB RAM host running the full Rattle compiler.

---

## What was proved (`verified-antt/`)

Every declaration below was verified from an empty cache with `antt check` (**109/109 admitted, 0 rejected, 0 holes, 0 warnings**) and independently rechecked with **`antt-core --show`**:

| Theorem | What it establishes | `antt-core` verdict | Dependencies | Native | Axioms |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `signal.Crypto.dh_comm` | Constructive DH commutativity (`dh_pair a b ≡ dh_pair b a`) | `passed` | 17 | 0 | `none` |
| `signal.Crypto.kem_correct` | ML-KEM-1024 encap/decap round-trip | `passed` | 19 | 0 | `none` |
| `signal.Crypto.sign_verify_correct` | XEdDSA/Ed25519 signature verification correctness | `passed` | 15 | 0 | `none` |
| `signal.Crypto.aead_roundtrip` | AEAD decrypt-after-encrypt correctness (via decidable `term_eq_b`) | `passed` | 25 | 0 | `none` |
| `signal.Crypto.pqxdh_key_agreement` | Alice & Bob derive identical `(rk, ck, pqr)` with or without OPK | `passed` | 30 | 0 | `none` |
| `signal.Proofs.all_model_security_queries_hold` | Conjunction of all **10** symbolic security properties below | `passed` | 231 | 0 | `none` |
| `signal.Proofs.sanity_honest_session` | Non-vacuity witness: concrete reachable honest PQXDH + Triple Ratchet trace | `passed` | 33 | 0 | `none` |

### The 10 proved security properties (`AllModelSecurityQueriesHold`)

Modeled after Google DeepMind's `Symbolic/Specifications/Security/{Queries,Model}.lean`:

1. **`ForwardSecrecy`** — Triple Ratchet message key secrecy unless directly exposed or an ancestor chain/DH break occurs.
2. **`PostCompromiseSecurity`** — Session recovers secrecy at any epoch `e > e_comp` after an earlier state compromise.
3. **`AliceInitiatorSecrecy`** (Bhargavan et al., Thm 7) — Initiator handshake block secrecy up to exact compromise/exposure excuses.
4. **`BobResponderSecrecy`** (Bhargavan et al., Thm 9) — Responder handshake block secrecy up to exact compromise/OPK/exposure excuses.
5. **`Authentication`** (Bhargavan et al., Thm 8) — Responder completion implies matching honest initiator run strictly earlier unless `ik_a` was compromised before `i`.
6. **`PeerAuthentication`** (Thm 1) — Peer authentication for Bob's responder session.
7. **`HandshakeForwardSecrecy`** (Thm 1) — Handshake keys remain secret under uncompromised prekeys and unbroken primitives.
8. **`KCIResistance`** (Thm 1) — Responder authentication holds even when Bob's own identity key `ik_b` is compromised.
9. **`SessionIndependence`** (Thm 1) — Compromising other sessions' prekeys does not leak the target session's handshake keys.
10. **`HNDLResistance`** (Thm 1) — Harvest-now-decrypt-later resistance: **even if `broken_dh` occurs**, unbroken ML-KEM-1024 + uncompromised `pqpk` keep handshake keys secret.

---

## Repository layout

| Path | Status | Contents |
| :--- | :--- | :--- |
| [verified-antt/antt-project.json](verified-antt/antt-project.json) | Verified | AnTT project mounting `std` from `../../rattle/antt/lib` |
| [verified-antt/src/Lib.antt](verified-antt/src/Lib.antt) | Verified | Library root (`Crypto`, `Model`, `Security`, `Proofs`) |
| [verified-antt/src/Crypto.antt](verified-antt/src/Crypto.antt) | Verified | Canonical-DH term algebra, `term_eq_b`, `pqxdh_key_agreement` |
| [verified-antt/src/Model.antt](verified-antt/src/Model.antt) | Verified | Snoc-list `Trace`, full Dolev–Yao `AttackerKnows` (with AEAD enc/dec), `Reachable`, `TraceDiscipline` |
| [verified-antt/src/Security.antt](verified-antt/src/Security.antt) | Verified | All 10 security property definitions + `AllModelSecurityQueriesHold` |
| [verified-antt/src/Proofs.antt](verified-antt/src/Proofs.antt) | Verified | Dolev–Yao secrecy invariant, all 10 proofs, `all_model_security_queries_hold`, `sanity_honest_session` |
| [MODULE.bazel](MODULE.bazel), [.bazelrc](.bazelrc), [BUILD.bazel](BUILD.bazel) | Draft | Full Rattle Bazel crate config (no hidden `axioms`) |
| [specs/](specs/), [lemmas/](lemmas/), [proofs/](proofs/), [src/lib.rt](src/lib.rt) | Draft | Rattle `.rt` state-machine scaffold with `#[total]` / `requires` / `ensures` contracts |
| [TRUSTED_BASE.md](TRUSTED_BASE.md) | Audit | Exact assumptions, hypotheses, and non-goals |

---

## Honest scope & explicit hypotheses

- **Explicit theorem hypotheses** (not hidden axioms):
  - `((tr : Trace) → ExposedOnlyKeys tr)` — direct `exposed_*` events only expose KDF/ratchet key blocks, never raw scalars or AEAD ciphertexts wrapping secret keys.
  - `TraceDiscipline tr` — unique `(role, owner)` key assignment, fresh uncompromised ephemerals (`ek`, `kem_r`, `dhs`), and exposure linkage (mirroring Google's `Model/Instance.lean` fresh-key allocator).
- **What is NOT proved here:**
  - Computational game-hopping bounds (like Google's `Computational/` layer / Theorem 2).
  - Compiled x86-64/AArch64 machine-code binary refinement (like Google's `libsignal-cli` ELF proof).
  - Side-channel / RNG security.
  - Full Rattle `.rt` compilation (`src/lib.rt`, `proofs/Lib.antt`), because bootstrapping the full Rattle compiler (`./bootstrap.sh`) requires ~32 GiB RAM and 4–6 hours on 12 cores.

---

## Reproduce the AnTT verification

Prerequisites: Rust (`cargo`), `gcc`, `git`, and ~10 GiB RAM / disk.

```bash
# 1. Clone anthropics/rattle next to this repo and build AnTT + antt-core
git clone --depth 1 https://github.com/anthropics/rattle.git ../rattle
(cd ../rattle/antt && cargo build --release -p antt -p antt-core)

# 2. Check from a fresh cache (expects 109/109 admitted, 0 rejected, 0 holes, 0 warnings)
FRESH=$(mktemp -d)
ANTT_CACHE_DIR="$FRESH" ../rattle/antt/target/release/antt check verified-antt/src

# 3. Independently recheck headline theorems with the Aeneas-verified slow kernel
../rattle/antt/target/release/antt-core --show signal.Crypto.pqxdh_key_agreement "$FRESH"
../rattle/antt/target/release/antt-core --show signal.Proofs.all_model_security_queries_hold "$FRESH"
../rattle/antt/target/release/antt-core --show signal.Proofs.sanity_honest_session "$FRESH"
```

*(Note: `verified-antt/antt-project.json` points `"std"` at `../../rattle/antt/lib`. Adjust that path if your `anthropics/rattle` checkout lives elsewhere.)*

---

## References & acknowledgements

- **Google DeepMind AlphaProof Code (`libsignal` verification):** [`google-deepmind/code-verification`](https://github.com/google-deepmind/code-verification) (Apache-2.0) — source of the 10 symbolic theorem structures mirrored in `verified-antt/src/Security.antt`.
- **Anthropic Rattle & AnTT:** [`anthropics/rattle`](https://github.com/anthropics/rattle) (Apache-2.0) — proof assistant, standard library, and `antt-core` slow kernel.

## License

[MIT](LICENSE) © 2026 Kotala Kishan Reddy.
