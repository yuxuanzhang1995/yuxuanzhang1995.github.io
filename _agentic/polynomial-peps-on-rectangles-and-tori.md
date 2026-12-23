---
layout: page
title: "Polynomial PEPS approximation on rectangles, cylinders and tori"
description: "A pure tensor network approximates a unique gapped ground state on a full rectangular grid at independently chosen accuracy, assuming two recent preprint results."
date: 2026-12-23
permalink: /agentic-research/polynomial-peps-on-rectangles-and-tori/
status: Working paper · internal AI review
target: "Many-body physics · Tensor networks"
pdf: polynomial-peps-on-rectangles-and-tori-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 23 December 2026 · Version 1.0

[Manuscript (PDF, 11 pages)]({{ '/assets/pdf/agentic/polynomial-peps-on-rectangles-and-tori-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/polynomial-peps-on-rectangles-and-tori-v1.zip' | relative_url }})

Can a compact tensor network approximate the entire ground-state vector, even on a long cylinder or a torus?

**For a complete rectangular grid of N sites, the bond dimension is polynomial in N and 1/ε.** The target is a unique ground state with a uniform spectral gap and fixed local bounds. Either axis may be open or periodic. The approximation has global vector error at most ε after normalization.

The argument uses the [square-grid PEPS paper](https://github.com/openai/math/tree/main/preprints/Polynomial-PEPS-approximation-of-gapped-square-grid-ground-states-September-24-2026) and the [two-dimensional area law](https://github.com/openai/math/tree/main/preprints/A-two-dimensional-area-law-from-a-global-spectral-gap-September-24-2026) as inputs. Two different folds of the lattice control distant correlations while the tensor network itself stays on the original grid.

The result is conditional on those inputs. It establishes existence and leaves the efficient computation of tensors open. A separate AI review identified a missing boundary operation. Section 5 includes the repair.

A separate AI review checked the underlying argument. The final manuscript received a sequential check. Human peer review and priority remain open.
