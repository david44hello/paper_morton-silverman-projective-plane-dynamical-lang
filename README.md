# The Morton–Silverman (1994) Conjecture Holds on the Projective Plane; Zariski-Dense Orbits Obey Dynamical Lang

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** v4  
**Permanent record:** https://mathpreprints.org/WFNNB.YLHMH  
**Preprint (Zenodo, v4):** https://doi.org/10.5281/zenodo.25561199  
**Zenodo (all versions):** https://doi.org/10.5281/zenodo.25156015  
**Hexagon:** https://hexagonmath.org/2612.01690  

## Summary

We prove the Morton–Silverman (1994) uniform boundedness conjecture effectively for arbitrary degree-d (d >= 2) endomorphisms of the projective plane P^2 over number fields of bounded degree [K:Q] <= D, building on the effective bounded-degree form of Vojta's conjecture of OpenAI (2026). More generally, for fixed map degree d >= 2 and bounded number-field degree D >= 1 across every dimension N >= 1, we establish effective uniform dynamical non-density for arbitrary endomorphisms of P^N—with no polynomial, split, or triangular restriction—and deduce Silverman's uniform dynamical Lang conjecture for all Zariski-dense orbits in every dimension, together with uniform preperiodic boundedness outside bounded-depth preimages of higher-dimensional periodic cycles. On P^2, genus-1 periodic curves reduce directly to our one-dimensional bound via degree-4 Lattes quotients, keeping the proof self-contained and effective without invoking Merel's uniform torsion theorem. The proof combines Ding-properness on (P^N, omega_FS) modulo PGL_{N+1}(C) with an SL_{N+1}-invariant bracket integral, a vertical log-discrepancy inequality, and a finite algebraic certificate search.

## Repository Contents

- `paper/morton_silverman_projective_plane_dynamical_lang_v4.pdf` — Manuscript (`v4`, 32 pages).
- `paper/morton_silverman_projective_plane_dynamical_lang_v4.tex` — Standalone public LaTeX source (`v4`).
- `CITATION.cff` — Machine-readable citation metadata.
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`.
- Tagged Lean 4 companion: [`tree/v2.01/lean`](https://github.com/david44hello/paper_morton-silverman-projective-plane-dynamical-lang/tree/v2.01/lean) (Apache License 2.0).
- Earlier releases: tags [`v1.04`](https://github.com/david44hello/paper_morton-silverman-projective-plane-dynamical-lang/tree/v1.04) and [`v3`](https://github.com/david44hello/paper_morton-silverman-projective-plane-dynamical-lang/tree/v3).

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_morton-silverman-projective-plane-dynamical-lang/tree/v2.01/lean (checked with `lake comparator` using `nanoda` 0.4.32; registered on Palomar at https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000020&version=1 ). 0 of 1 checked statement is proved unconditionally, and 1 (uniform pullback-ideal stabilization and the conditional Dynamical Lang invariant-locus and canonical-height lower-bound implication of Theorem 1.2 part 2 (whose pullback-ideal stabilization, finite degree-B orbit test, and Call–Silverman canonical-height convergence clauses are proved unconditionally)) is proved from the bounded-degree hypersurface containment of Theorem 1.1 for a fixed infinite field K with admissible absolute values and endomorphism f, together with a scalar moduli-height inequality H <= C M representing Lemma 2.1, passed as theorem inputs (not formalized in Lean, and not custom Lean axioms) (26 separate supporting declarations at tag v2.01 are outside this single checked comparison). Theorems 1.1, 1.3, and 1.4, Corollary 1.5, the reduced-subscheme and uniform-constant conclusions of Theorem 1.2, the Kähler-analytic estimates of Section 3, the log-resolution and Vojta inputs of Section 4, and the effective Northcott estimates of Appendix A are not formalized as stated.

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-20 12:55:57 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980929** (`2026-12-20 13:23:47 UTC`)
- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](timestamps/v4/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 10:26:24 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981310** (`2026-12-23 13:40:58 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
