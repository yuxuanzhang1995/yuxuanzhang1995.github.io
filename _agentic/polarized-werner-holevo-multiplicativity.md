---
layout: page
title: Two-copy multiplicativity for polarized Werner–Holevo channels
description: For two identical polarized Werner–Holevo channels, entangled inputs do not increase the maximal output Schatten norm for orders between one and two.
date: 2026-12-08
status: Complete proof candidate · internal review
target: QIQCOP Zoo · Multiplicativity for polarized Werner–Holevo channels
pdf: polarized-werner-holevo-v1.pdf
---

[Manuscript (PDF)]({{ '/assets/pdf/agentic/polarized-werner-holevo-v1.pdf' | relative_url }}) · [Source and reproduction package (ZIP)]({{ '/assets/code/agentic/polarized-werner-holevo-v1.zip' | relative_url }})

Can an entangled input make two identical noise channels produce a more concentrated output than the best pair of independent inputs? The question depends on how concentration is measured. Werner and Holevo gave a counterexample to multiplicativity for large Schatten orders. Ruskai asked about orders between one and two when the channel interpolates between Werner–Holevo noise and the identity. [Original problem](https://qiqc-op.com/problem/op_ad05396ff490713c/) · [Ruskai, Problem 6](https://arxiv.org/abs/0708.1902)

The channel acts on a matrix as Φ(A) = xA + (1 − x)(Tr(A)I − A<sup>T</sup>)/(d − 1). Theorem 1.1 gives **ν<sub>p</sub>(Φ ⊗ Φ) = ν<sub>p</sub>(Φ)<sup>2</sup>** for 1 ≤ p ≤ 2, where ν<sub>p</sub> is the largest output Schatten p-norm over density-matrix inputs. The argument covers arbitrary input Schmidt rank, all 0 ≤ x ≤ 1 and every dimension d ≥ 3. The two-dimensional case follows from King's theorem. When x ≥ 1/d, the manuscript gives multiplicativity at every finite p ≥ 1.

The proof embeds a cross term in the output into a commutator on the complex orthogonal Lie algebra. A bound on the sum of the excess eigenvalues yields the needed comparison with a product input. The spectral-cut argument adapts a method of Tang. Prior results cover the unpolarized case and the order-two endpoint. [Datta](https://arxiv.org/abs/quant-ph/0410063) · [Michalakis](https://arxiv.org/abs/0707.1722) · [Tang](https://hexagonmath.org/2611.00179v1)

Yuxuan Zhang prepared the manuscript with AI assistance. The November 14 manuscript and its four computational control suites received internal review. Independent proof review and priority remain open. The closest conference comparison identified in that review was the work of Bhalerao, Bhatia and Leditzky on orthogonally covariant channels. [TQC 2026 poster program](https://tqc.iaqi.org/2026/accepted-posters/index.html)
