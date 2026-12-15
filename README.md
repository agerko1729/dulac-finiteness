# Dulac finiteness in Lean 4

Every fixed planar polynomial vector field with real coefficients has
finitely many limit cycles. The main theorem is
[`Dulac.dulac_finiteness`](Dulac/Finiteness.lean). Its type is
`Dulac.DulacFiniteness`. There are no assumptions on the coefficients,
degrees, singularities, or behaviour at infinity. It gives no uniform
bound in terms of degree.

**Manuscript** · [Read the PDF](manuscript/paper.pdf) · [LaTeX source](manuscript/paper.tex) · [Abstract, build instructions and proof guide](manuscript/README.md)

**Palomar** · [PALOMAR-2026-12-15-000072, version 1](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-15-000072&version=1) registers the Lean theorem at [`a907dbd`](https://github.com/agerko1729/dulac-finiteness/tree/a907dbd98ab35dcbb78eade4029bd3110484548b). The manuscript linked above was added later.

```lean
import Dulac

example (P Q : MvPolynomial (Fin 2) ℝ) :
    (Dulac.limitCycles (Dulac.field P Q)).Finite :=
  Dulac.dulac_finiteness P Q
```

[Trajectory.lean](Dulac/Trajectory.lean) gives the definitions. A limit
cycle is the image of an entire nonconstant solution with a positive
period. Some open neighbourhood of that image must contain no other
whole nonconstant periodic orbit. Reparametrizations with the same image
count once.
The [isolation equivalence](examples/Hausdorff.lean) proves that this
definition agrees with isolation in Hausdorff distance among periodic
orbit images for every polynomial field.

## Build and verify

The [verification record](docs/Verification.md) gives the completed build,
axiom audit, kernel checks and export hash.

Use the version in [lean-toolchain](lean-toolchain) and the dependency
revisions pinned in [lake-manifest.json](lake-manifest.json). From a fresh
checkout with Lean and Lake on the path, run

```sh
lake exe cache get
lake build
lake env lean scripts/Audit.lean
lake env lean examples/Circle.lean
lake env lean examples/Hausdorff.lean
```

The first command obtains precompiled mathlib dependencies. It can be
omitted if they are already available. The proof builds independently of other projects by the maintainer.

[Audit.lean](scripts/Audit.lean) independently spells out the
proposition using only mathlib definitions, proves that it agrees
definitionally with the target, and applies the final theorem to it.
It requires every module under `Dulac/` to be imported. It checks
the theorem's exact type and the transitive axiom dependencies of all
declarations in those modules, including private ones. The only
allowed axioms are `propext`, `Classical.choice` and `Quot.sound`.
In particular, a sorry or an extra premise fails the check.

To replay the theorem and all its dependencies in an empty Lean
kernel environment, run

```sh
lake env leanexport Dulac -- Dulac.dulac_finiteness > .lake/build/dulac_finiteness.ndjson
lake env leanchecker --from-export .lake/build/dulac_finiteness.ndjson
```

On PowerShell 7.4 or newer the [verification script](scripts/Verify.ps1)
builds the project, checks the statement and axioms, and verifies the
unit circle and isolation examples. Use `-Replay` to run the export and kernel replay.
Use `-Nanoda` to run those steps and check the same export in the
independent Nanoda kernel. The export is large and stays in
`.lake/build/`.

```powershell
.\scripts\Verify.ps1 -Nanoda
```

If Lake is absent from the path, supply `-LeanBin` with the directory
containing the pinned Lean binaries.

## Palomar statement

[Challenge.lean](Challenge.lean) states individual finiteness directly with
mathlib definitions. Its single placeholder specifies the statement for
Comparator. [Statement.lean](Statement.lean) reproduces the two definitions
under exactly the imports of the Challenge. This keeps the implicit
instance arguments identical. [Solution.lean](Solution.lean) imports
that statement and the proof library. It has no dependency on the Challenge. See
[comparator.json](comparator.json) and [formalization.yaml](formalization.yaml)
for the comparison and provenance.

## What is formalized

The main theorem is the polynomial case of the classical finiteness
theorem of Écalle and Ilyashenko. The [public manuscript](manuscript/README.md)
states it as Theorem 1.1 on page 2. Appendix D compares the written and
formal proofs. Both rule out accumulating isolated fixed points of a finite
composition of local passages. They differ in the construction of the
passages, recovery of coefficients and the geometric argument.

The proof at [`a907dbd`](https://github.com/agerko1729/dulac-finiteness/tree/a907dbd98ab35dcbb78eade4029bd3110484548b)
cites a private September 2026 draft of 219 pages, Theorem 1.1 on page 3.
The public text is a later revision. The source comments, guides below
and `formalization.yaml` retain the reference to the earlier draft.
The checked Lean proof is unchanged.

| Public revision | Earlier draft | Proof in Lean |
| --- | --- | --- |
| §§7–8 | §§7–8 | [Trajectories, graphs and return words](docs/Dynamics.md) |
| §7 | §7 | [Compactification and termination of polynomial blow-ups](docs/Resolution.md) |
| §§4–5 | §§2, 5 | [Saddle and saddle-node transitions](docs/Passages.md) |
| §4 and Appendix C | §2 and Appendix C | [Direct sectorial normalization](docs/Normalization.md) |
| §2 and Appendix E | §3 | [Recovery on winding domains by the maximum principle](docs/Recovery.md) |
| §§3, 6 | §§4, 6 | [Chamber functions, separated scales and the sign of a word](docs/Words.md) |

The scope is a complete proof of the finiteness theorem. The manuscript's
independent examples and auxiliary results unused by this proof, including
the general classification and Borel summability results, are outside
that scope.

## Dependencies and examples

* [mathlib](https://github.com/leanprover-community/mathlib4/tree/56a005855ea17e0b0958f73ec801ae140b0a1679)
  provides the algebra, analysis, topology and ODE foundations.
* [Rado Kirov's Jordan curve proof](https://github.com/rkirov/jordan_pick/blob/7905cd4c75038b823a8204e5474996905dd50800/JordanPick/JordanCurve.lean)
  supplies planar separation.
* The analytic flow code adapts parts of Alex Gerko's FourCycles
  formalization. See the [license](docs/FourCycles-LICENSE.txt).
* [Circle.lean](examples/Circle.lean) proves that a cubic polynomial field
  has exactly the unit circle as its limit cycle.
* [Quadratic.lean](examples/Quadratic.lean) compares the definitions with
  FourCycles and recovers the bound of four for quadratic fields. This
  optional test requires the separate H(2) library. The finiteness proof
  is independent of the quadratic bound.

## Licence

The [0BSD licence](LICENSE) covers the software in this repository.
It does not apply to the manuscript text or figures.
