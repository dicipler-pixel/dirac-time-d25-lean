# dirac-time-d25-lean

**Jeromie Beasley**

Lean 4 source for the D25 and D27 results cited by *Count Me as One, with the Dirac Anchor
Recovered* (combined paper v4, Zenodo [10.5281/zenodo.24403983](https://doi.org/10.5281/zenodo.24403983)).
The paper cites commit `6c34d2c2a285622536f4706a337d778edca472d5`. This README was added in a
later commit; no Lean source changed after `6c34d2c2`.

- `DiracTimeD25/ChiralEta.lean`, `AlexanderWall.lean`, `CircleOdometer.lean`: D25 (commit `cb2f1b2c`)
- `DiracTimeD25/BhlBoundaryTest.lean`: D27, the Bringmann–Hikami–Lovejoy (2010) signed-boundary checks
- Toolchain: `leanprover/lean4:v4.36.0-rc2` (`lean-toolchain`)
- Mathlib: `e8ba86fa9744dd8d90f48c1752bc735f61a4ca81`, pinned in `lake-manifest.json`.
  `lakefile.toml` says `rev = "master"`, so don't run `lake update`, or you'll move off the pin.

The same files are also in [cmao-combined-lean](https://github.com/dicipler-pixel/cmao-combined-lean),
which has the full verification harness (`scripts/verify.py`).

## Check it

```sh
git checkout 6c34d2c2a285622536f4706a337d778edca472d5
lake exe cache get
lake build
lake env lean Axioms.lean   # prints #print axioms for the main theorems
```
