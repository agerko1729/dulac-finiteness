# Dulac finiteness through recovery on winding domains

[Read the PDF](paper.pdf) · [Download the PDF](https://raw.githubusercontent.com/agerko1729/dulac-finiteness/main/manuscript/paper.pdf) · [Full LaTeX source](paper.tex)

## Abstract

We give an independent proof that each real polynomial vector field in the plane has finitely many limit cycles. Ilyashenko and Écalle published proofs in 1991 and 1992, respectively. Yeung has questioned a closure argument in Ilyashenko's monograph. Here an accumulating family of cycles would give a return map with isolated fixed points tending to an endpoint. We prove that every admissible composition of local passages either equals the identity or has displacement of constant strict sign near the endpoint. To detect displacements smaller than every power, we recover coefficients on domains winding around the origin, represent exponential scales by independent variables and pair the lateral factors at each saddle-node. A companion Lean 4 proof uses direct sectorial constructions, maximum modulus and local realization of the return map. We describe which conclusions the two proofs share.

## Typesetting

The single file `paper.tex` includes all formulas, figures, tables, appendices
and references. Use pdfLaTeX with a full TeX Live installation. From this
directory, run three passes to resolve the contents and references.

```sh
pdflatex -no-shell-escape -halt-on-error paper.tex
pdflatex -no-shell-escape -halt-on-error paper.tex
pdflatex -no-shell-escape -halt-on-error paper.tex
```

The result is `paper.pdf`. The manuscript and Lean library build independently.

## Reading the two proofs

Page 2 gives the main theorem and its deduction from two results.
Proposition 8.27 extracts a return map with isolated fixed points tending
to an endpoint. Theorem 6.39 excludes these fixed points by showing
that the displacement either vanishes identically or has constant strict sign.

The following guide uses the numbering of the public text. Pages refer
to the 252-page pdfLaTeX build and may vary slightly with the TeX installation.
Declaration names omit the prefix `Dulac.`

| Result in the public text | Where to start in Lean |
| --- | --- |
| Theorem 1.1, p. 2 | [`dulac_finiteness`](../Dulac/Finiteness.lean) and [the independent statement check](../scripts/Audit.lean) |
| Theorem 2.18, p. 31, and Theorem E.1, p. 234 | [`Recovery.Presentation.eqOn_iff`](../Dulac/Recovery/Quasianalytic.lean) |
| Theorem 3.13, p. 43, and Proposition 3.49, p. 74 | [`Algebra.InChamber.injective`](../Dulac/Algebra/Linear.lean) and [`Algebra.InParam.implicit`](../Dulac/Algebra/Implicit.lean) |
| Theorem 5.5, p. 134 | [`Surface.elementary_local_words`](../Dulac/Finiteness.lean), [`Saddle.powers`](../Dulac/Saddle/Powers.lean) and [`SaddleNode.nonempty_passage`](../Dulac/SaddleNode/Theorem.lean) |
| Theorem 6.39, p. 162 | [`ReturnMap.Word.admissible_trichotomy`](../Dulac/ReturnMap/Realization.lean) |
| Proposition 7.12, p. 172 | [`Resolution.resolved`](../Dulac/Resolution/Termination.lean) |
| Proposition 8.27, p. 192 | [`Surface.GraphLimit.isolated_return_word`](../Dulac/Dynamics/DulacWords.lean) |

Appendix D, pp. 228–232, distinguishes the conclusions shared by the
two proofs from the intermediate results that Lean does not check.
The formal argument uses direct sectorial constructions, a maximum-modulus
proof of recovery and local realization of the scalar return map. The full
classification and Borel summability results and the geometric construction
on a whole interval are outside its scope. Appendix E gives a written
maximum-modulus proof of Theorem 2.18(i)–(iv).

The formalization references an earlier draft. Its original section
numbers remain in the [proof guides](../README.md#what-is-formalized).
For a numbered reference in a Lean comment, look up the file and
line at [`a907dbd`](https://github.com/agerko1729/dulac-finiteness/tree/a907dbd98ab35dcbb78eade4029bd3110484548b)
in the [citation table](proof-citations.csv). It gives the corresponding
results and LaTeX labels in the public revision. A slash separates
multiple citations. For a range the table names both endpoint labels.
Some statements have split, so the correspondence can depend on
where a citation occurs.

The public revision has the same main conclusion. Appendix D.1 records
the reconstruction of the source from a typeset draft and the use of
OpenAI Codex in preparing the proofs and manuscript.

## Licence

The repository's [0BSD software licence](../LICENSE) does not cover the
manuscript text or figures. No separate reuse licence is granted here.
