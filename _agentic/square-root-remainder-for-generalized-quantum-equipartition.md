---
layout: page
title: A square-root remainder for generalized quantum equipartition
description: For two families of quantum hypotheses that can both change with blocklength, the testing divergence stays within square-root order of its leading term.
date: 2026-12-16
status: Working paper · independent AI review
target: Quantum information · hypothesis testing
pdf: generalized-quantum-equipartition-v1.pdf
---

Yuxuan Zhang · 16 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/generalized-quantum-equipartition-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/generalized-quantum-equipartition-v1.zip' | relative_url }})

A test has to distinguish two possible sources of quantum data. Each source can prepare many different states, and the allowed states may change as we collect more systems. How accurately does the asymptotic error rate predict the performance of a finite experiment?

For the families in the [generalized equipartition question](https://qiqc-op.com/problem/op_eb5ca2d40deb7a38/), the answer is **within a constant times the square root of the blocklength**. Fix the allowed probability of rejecting the null. On both sides of the leading term <i>nD</i><sup>∞</sup>, the deviation of the hypothesis-testing divergence is at most <i>K</i><sub>ε</sub>√<i>n</i> for all sufficiently large <i>n</i>. The earlier general estimate of [Fang, Fawzi and Fawzi](https://arxiv.org/abs/2411.04035) had order <i>n</i><sup>2/3</sup> log <i>n</i> at fixed error.

The difficulty is that a test designed for one pair of states might fail on a different pair. The proof first finds a single observable that selects the relevant product states. It controls fluctuations at a relative-entropy minimizer and uses the optimality condition there to bound the cost of a test against every alternative at once.

To reach correlated null states, we purify a symmetric state and compare a coherent measurement with a small random rotation. The comparison holds in trace norm across the entire symmetric space. An operator inequality then removes the extra register, keeping the logarithmic cost of the rotations within square-root order.

The result assumes compact convex families, permutation symmetry, tensor stability of the sets and their positive polars, and the specified linear growth bounds. It allows unnormalized alternatives. The coefficient of the square-root term remains undetermined.

A separate AI reviewer checked the proof and prior work and contributed the shorter heat-kernel argument in the paper. The accompanying numerical tests cover selected matrix identities. Human peer review and priority confirmation remain open.
