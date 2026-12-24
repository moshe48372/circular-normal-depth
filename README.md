# An explicit normal-depth formula for circular pipes and channels, accurate to 1e-8

**Author:** Moshe Barak (Independent) — ORCID: [0009-0002-5772-2058](https://orcid.org/0009-0002-5772-2058)

**Preprint DOI:** [10.5281/zenodo.25611987](https://doi.org/10.5281/zenodo.25611987)

**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Abstract

Steady uniform (normal) flow in a partly full circular pipe or channel is governed by the Manning discharge relation, but design requires the inverse problem: finding the normal depth for a prescribed discharge. With eta = y/D and beta = nQ/(D^(8/3) sqrt(S)) in SI units, the exact implicit relation has a square-root fold at maximum discharge, beta_max = 0.3352819680 at eta_max = 0.9381812162. Published explicit regressions report maximum errors from 0.35% down to a reported 0.07%, mostly restricted to eta <= 0.82. This preprint gives a single explicit formula for the whole lower branch, 0 <= eta <= eta_max. The change of variable u = sqrt(1 - (beta/beta_max)^(6/13)) removes both the small-depth power law and the fold singularity, and a degree-5/5 Chebyshev rational approximation in u then gives eta directly. Its maximum relative error is at most 1e-8 by a dense-grid and Lipschitz argument (observed 3.6e-11 on the fitting grid and 8.2e-9 in floating point near the ill-conditioned fold); a compact 4/4 variant reaches 7.2e-8. No iteration or trigonometric evaluation is needed: a C implementation takes 106-161 ns, versus about 20 microseconds for bisection. The literature search was web-based and not exhaustive, and the error bounds are numerical rather than interval-arithmetic proofs.

## Files

- `circular-normal-depth.pdf` — the preprint.
- `circular-normal-depth.zip` — accompanying archive (code/data as provided with the preprint).
- `CITATION.cff` — citation metadata.

## Keywords

normal depth; circular channel; Manning equation; sewer design; explicit formula; rational approximation

## AI disclosure

Muse (Meta) contributed substantially to this work under the author's direction; the author is responsible for the content.

## Citation

Barak, Moshe (2026). *An explicit normal-depth formula for circular pipes and channels, accurate to 1e-8*. Zenodo. https://doi.org/10.5281/zenodo.25611987
