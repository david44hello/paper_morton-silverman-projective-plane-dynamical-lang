# The Morton–Silverman (1994) Conjecture Holds on the Projective Plane; Zariski-Dense Orbits Obey Dynamical Lang

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (First version: December 13, 2026; This version: December 20, 2026 UTC; mathematics unchanged since `v2`, Palomar registry link added)
**Preprint:** [Zenodo DOI 10.5281/zenodo.25156015](https://doi.org/10.5281/zenodo.25156015) ([v2: 10.5281/zenodo.25344981](https://doi.org/10.5281/zenodo.25344981)) | [Hexagon 2612.01690](https://hexagonmath.org/2612.01690)

## Summary

We prove the Morton–Silverman (1994) uniform boundedness conjecture effectively for arbitrary degree-d (d >= 2) endomorphisms of the projective plane P^2 over number fields of bounded degree [K:Q] <= D, building on the effective bounded-degree form of Vojta's conjecture of OpenAI (2026). More generally, for fixed map degree d >= 2 and bounded number-field degree D >= 1 across every dimension N >= 1, we establish effective uniform dynamical non-density for arbitrary endomorphisms of P^N—with no polynomial, split, or triangular restriction—and deduce Silverman's uniform dynamical Lang conjecture for all Zariski-dense orbits in every dimension, together with uniform preperiodic boundedness outside bounded-depth preimages of higher-dimensional periodic cycles. On P^2, genus-1 periodic curves reduce directly to our one-dimensional bound via degree-4 Lattes quotients, keeping the proof self-contained and effective without invoking Merel's uniform torsion theorem. The proof combines Ding-properness on (P^N, omega_FS) modulo PGL_{N+1}(C) with an SL_{N+1}-invariant bracket integral, a vertical log-discrepancy inequality, and a finite algebraic certificate search. Key deductions and supporting results are verified in Lean.

## Repository Contents

- `paper/morton_silverman_projective_plane_dynamical_lang_v3.pdf` — Manuscript (`v3`, 32 pages; MD5 `592d01415a965f28fc703f6bb2bd19c9`)
- `paper/morton_silverman_projective_plane_dynamical_lang_v3.tex` — Public LaTeX source (MD5 `89fd99816949b03d8d2ea3ee992e0d1e`)
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Formal Verification Companion

Key deductions and supporting results are formalized in Lean 4 at the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_morton-silverman-projective-plane-dynamical-lang/tree/v2.01/lean) (Apache-2.0). The single theorem compared with `lake comparator` using `nanoda 0.4.32` and registered on Palomar at [`PALOMAR-2026-12-18-000020`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000020&version=1) (December 18, 2026) covers only the pullback-ideal stabilization and conditional height theorem; supporting declarations at `v2.01` remain separate from that single registered comparison.

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-20 12:55:57 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980929** (`2026-12-20 13:23:47 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
