# 1-motives and abelian periods

**Kenan Jiang** · Two companion preprints · [Mathematics collection](https://github.com/LabmemJiang/math#number-theory)

The first paper asks which periods of a Deligne 1-motive remain algebraically independent once the periods of its abelian part are known. The second studies the pure abelian case. The relative results in the first paper can be read independently of the normalizer argument in the second.

## 1. Period fields of 1-motives, common logarithms and integrals of the third kind

[Paper · 14 pages](one-motive-periods/main.pdf) · [LaTeX](one-motive-periods/main.tex)

Theorem 1.1 identifies the relative transcendence degree with the dimension of the unipotent radical, even when both the map from the lattice and the semiabelian extension are nontrivial. Theorem 1.2 identifies the logarithms shared with iterated integrals on punctured lines. Section 6 gives nine explicit elliptic integrals. Section 7 studies the joint motivic group with higher path objects under additional mixed Tate realization and density hypotheses.

## 2. A rational envelope for abelian periods and a split-prime normalizer criterion

[Paper · 17 pages](abelian-period-envelope/main.pdf) · [LaTeX](abelian-period-envelope/main.tex)

Theorem 1.2 gives an action of the rational envelope of the connected arithmetic groups on the algebraic locus of the comparison matrix. Theorem 2.2 reduces genericity of the pure comparison to a normalizer criterion at a split prime. Sections 3–8 reconstruct the split case of [OpenAI’s normalizer argument](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-Mumford-Tate-conjecture-for-abelian-varieties-December-11-2026/paper.pdf#page=5) using symmetric theta coordinates, a trace projection and levels in the symplectic similitude group.

Both papers state the path comparison input they use. See [DQual](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/MixedTate/LoopD/Qual.lean) and Section 2 of the first paper for the passage to relative first homology.

## Build a paper

From either paper directory, run the following command twice with TeX Live. Replace `OUTPUT_DIRECTORY` with a separate existing directory outside the repository for each paper.

~~~sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
~~~
