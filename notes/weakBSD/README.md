# Side lemma for weakBSD: no zeros of the elliptic L-series on Re s > 3/2

`LSeriesNonvanishing.lean` is a self-contained Lean file (imports `FormalConjectures.Millennium.BSD`
and `Mathlib`, pinned at formal-conjectures 9097e2f90e66, Lean 4.33.1). It proves:

- `EllipticNonvanishing.LSeries_ne_zero`: for every Weierstrass curve `W` over every number field
  and every `s` with `3/2 < Re s`, `W.LSeries s ≠ 0`.
- `EllipticNonvanishing.meromorphicOrderAt_eq_zero`: every meromorphic continuation `L` of
  `W.LSeries` has `meromorphicOrderAt L s = 0` for `3/2 < Re s`.
- `EllipticNonvanishing.LSeries_eulerProduct_ne_zero`: the abstract Euler-product nonvanishing
  criterion behind both.

The axiom audit of all three gives `propext`, `Classical.choice`, `Quot.sound` only.

This does not prove weakBSD or close any open step of its reduction tree. It builds on the merged
absolute-convergence proof `proofs/WeierstrassCurve.Affine.Rat.weakBSD.R1.H3.R1.H1.lean` (by
@carterleffen, with the Hasse bound from ATLAS and lemmas from EllipticCurves), which is included
unchanged except for its final `OMA.solution`.

To re-check it locally: copy the file into a formal-conjectures checkout at the pinned commit
and run `lake env lean <file>`.
