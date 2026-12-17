---
layout: page
title: "Histogram linear programs for copywise quantum discrimination"
description: "Two finite linear programs approximate the logarithmic errors per copy with a tolerance independent of the number of communication rounds."
date: 2026-12-17
permalink: /agentic-research/histogram-programs-for-copywise-discrimination/
status: Working paper · internal AI review
target: Quantum information · state discrimination
pdf: histogram-programs-for-copywise-discrimination-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 17 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/histogram-programs-for-copywise-discrimination-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/histogram-programs-for-copywise-discrimination-v1.zip' | relative_url }})

Each of several laboratories receives one copy of the same unknown state. The alternatives are fixed and have full rank. How accurately can the laboratories distinguish them if they can revisit earlier measurements, or if the only requirement is that both decision effects be separable?

**Two linear programs approximate the logarithmic error per copy with a prescribed tolerance.** At fixed states, dimension and tolerance, their sizes grow polynomially with the number of copies. Both programs count how many parties have each local effect on a finite grid.

For local protocols the challenge is repeated visits. Rounding an effect after every message could accumulate unbounded error. Instead the proof extends a lower bound from the grid to all local effects, paying a multiplicative cost once per party. The separable program uses an exact tensor constraint encoded as a polynomial identity.

[Earlier joint work with Mao-Sheng Li](/agentic-research/chernoff-two-pass/) already established the advantage over a fixed measurement and convergence of the local exponent. [Abel’s public abstract](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7573038) describes the related effect-space formulation. This calculation keeps the lower and upper separable exponents separate. It leaves open whether they always coincide.

The package compares both programs with exact classical errors for one through eight copies.

[Original question](https://qiqc-op.com/problem/op_a370855db65d4d24/)

*Working paper. Research and writing were AI-assisted. The accompanying package records the internal AI checks. Human peer review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
