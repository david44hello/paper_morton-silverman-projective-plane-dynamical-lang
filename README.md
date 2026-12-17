# The Morton–Silverman (1994) Conjecture Holds on the Projective Plane; Zariski-Dense Orbits Obey Dynamical Lang

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (First version: December 13, 2026; This version: December 17, 2026)  
**Preprint:** [Zenodo DOI 10.5281/zenodo.25156015](https://doi.org/10.5281/zenodo.25156015) ([v2: 10.5281/zenodo.25344981](https://doi.org/10.5281/zenodo.25344981)) | [Hexagon 2612.01690](https://hexagonmath.org/2612.01690)

## Summary

We prove the Morton–Silverman (1994) uniform boundedness conjecture effectively for arbitrary degree-d (d >= 2) endomorphisms of the projective plane P^2 over number fields of bounded degree [K:Q] <= D, building on the effective bounded-degree form of Vojta's conjecture of OpenAI (2026). More generally, for fixed map degree d >= 2 and bounded number-field degree D >= 1 across every dimension N >= 1, we establish effective uniform dynamical non-density for arbitrary endomorphisms of P^N—with no polynomial, split, or triangular restriction—and deduce Silverman's uniform dynamical Lang conjecture for all Zariski-dense orbits in every dimension, together with uniform preperiodic boundedness outside bounded-depth preimages of higher-dimensional periodic cycles. On P^2, genus-1 periodic curves reduce directly to our one-dimensional bound via degree-4 Lattes quotients, keeping the proof self-contained and effective without invoking Merel's uniform torsion theorem. The proof combines Ding-properness on (P^N, omega_FS) modulo PGL_{N+1}(C) with an SL_{N+1}-invariant bracket integral, a vertical log-discrepancy inequality, and a finite algebraic certificate search. Elementary steps of the proofs are verified in Lean.

## Repository Contents

- `paper/morton_silverman_projective_plane_dynamical_lang_v2.pdf` — Manuscript (`v2`, 32 pages; MD5 `f2057e5f0cd0116b33591ce544d6ade7`)
- `paper/morton_silverman_projective_plane_dynamical_lang_v2.tex` — Public LaTeX source (MD5 `e24e8f981b05eceec0c481ee152d8f1f`)
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Formal Verification Companion

Elementary steps of the proofs are formalized in Lean 4 at the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_morton-silverman-projective-plane-dynamical-lang/tree/v2.01/lean) (Apache-2.0).

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).
