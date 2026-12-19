# Completely contractive approximation on noncommutative L^p-spaces of SL₃ lattices

**[Xudong Lai](https://orcid.org/0000-0002-8645-7137) and [Siyu Liu](https://orcid.org/0009-0008-3992-4653)**

Preliminary Research Manuscript · Not peer reviewed · 19 December 2026

[PDF](https://github.com/beiduoa620-jpg/sl3-ccap/releases/download/v1.0.0/sl3-ccap-v1.0.0.pdf) · [LaTeX source](https://github.com/beiduoa620-jpg/sl3-ccap/releases/download/v1.0.0/sl3-ccap-latex-v1.0.0.zip) · [Release v1.0.0](https://github.com/beiduoa620-jpg/sl3-ccap/releases/tag/v1.0.0) · [Hexagon 2612.04201v1](https://hexagonmath.org/2612.04201v1) · [Zenodo DOI 10.5281/zenodo.25415129](https://doi.org/10.5281/zenodo.25415129)

## Abstract

De la Salle asked whether L^p(VN(SL₃(ℤ))) has the completely bounded approximation property (CBAP) for some 2 < p ≤ 4. We prove that it has the completely contractive approximation property (CCAP) for every such p. More generally, let F be a non-discrete local field and Γ a lattice in SL₃(F). For 1 < p < ∞, the operator space approximation property, the CBAP and the CCAP of L^p(VN(Γ)) are equivalent and hold exactly when 4/3 ≤ p ≤ 4. For every discrete subgroup Γ of SL₃(F), a single sequence of finitely supported Fourier multipliers establishes the CCAP throughout this range. We deduce that SL₃(F) has the completely bounded Schur approximation property exactly for 4/3 ≤ p ≤ 4. At p = 4, the approximation theorem shows that the group factors VN(SL₃(ℤ)) and VN(PSLᵣ(ℤ)) are not stably isomorphic for any integer r ≥ 5.

## Versions

The PDF, LaTeX manuscript and BibTeX file are identical to those on [Hexagon 2612.04201v1](https://hexagonmath.org/2612.04201v1), posted on 19 December 2026. The archive version v1.0.0 follows its own numbering.

The authors submitted the revision as v2 of [arXiv:2612.13184](https://arxiv.org/abs/2612.13184). At the time of this release, arXiv displayed only [v1](https://arxiv.org/abs/2612.13184v1), submitted on 8 December 2026 under the title *Sharp Exponents for Completely Bounded Schur Approximation on SL₃ Groups*.

## Building the paper

From the repository root or the extracted source directory, run the following commands with a TeX distribution that includes pdfLaTeX, BibTeX and latexmk.

```sh
cd paper
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

The source consists of [main.tex](paper/main.tex) and [references.bib](paper/references.bib). The [archived PDF](paper/main.pdf) carries the Hexagon identifier on the first page. A local build omits that stamp.

To verify the downloaded PDF and source ZIP, place [SHA256SUMS](https://github.com/beiduoa620-jpg/sl3-ccap/releases/download/v1.0.0/SHA256SUMS) in the same directory and run `shasum -a 256 -c SHA256SUMS`.

## Citation

Xudong Lai and Siyu Liu. *Completely contractive approximation on noncommutative L^p-spaces of SL₃ lattices*. Preprint, archive v1.0.0, 2026. [doi:10.5281/zenodo.25415129](https://doi.org/10.5281/zenodo.25415129)

See [CITATION.cff](CITATION.cff) for the citation metadata. The DOI becomes active when Zenodo publishes the record.

## Rights and disclosure

© 2026 Xudong Lai and Siyu Liu. [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). See [Rights](RIGHTS.md) and [AI disclosure](AI_USAGE.md).
