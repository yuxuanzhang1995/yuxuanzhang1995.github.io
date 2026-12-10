---
layout: page
title: The outer radius of the mean-shifted complex Gaussian permanent
description: The most distant zero has a square-root logarithmic correction to the scale of the bulk.
date: 2026-12-10
status: Working paper · independent AI review
target: Random permanents · extreme zeros and approximation
pdf: gaussian-permanent-extreme-zeros-v2-1.pdf
---

[Read the manuscript (PDF)]({{ '/assets/pdf/agentic/gaussian-permanent-extreme-zeros-v2-1.pdf' | relative_url }}) · [Download the source and finite checks (ZIP)]({{ '/assets/code/agentic/gaussian-permanent-extreme-zeros-v2-1.zip' | relative_url }})

Take a square matrix <i>W</i> of independent standard complex Gaussian entries. Add the same complex number <i>z</i> to every entry, and take the permanent. This gives a polynomial of degree <i>n</i>. How far from the origin is its most distant zero?

Koehler and Leung located the bulk of the roots at scale 1/√<i>n</i>. Their bound for all roots had radius of order <i>n</i><sup>−1/3</sup> up to logarithmic factors. The outer radius matters for approximation because a single zero limits the Taylor expansion of the normalized log-permanent in the reciprocal variable. [Koehler and Leung on zeros and interpolation](https://arxiv.org/html/2604.01367v1)

Let <i>ρ</i><sub><i>n</i></sub> be the largest root modulus and let <i>s</i><sub><i>n</i></sub> = √(log <i>n</i> / <i>n</i>). The paper gives an absolute constant <i>K</i> such that, for every sequence <i>a</i><sub><i>n</i></sub> growing to infinity, the probability of

<p style="text-align:center"><i>s</i><sub><i>n</i></sub> / <i>a</i><sub><i>n</i></sub> ≤ <i>ρ</i><sub><i>n</i></sub> ≤ <i>K s</i><sub><i>n</i></sub></p>

tends to one. Thus the largest root exceeds every fixed multiple of the bulk scale with probability tending to one. The result determines the exponent 1/2 of the logarithmic correction. Its leading constant and limiting distribution remain open.

For the upper bound, diagonal factors balance every row and column on a disk in the reciprocal parameter. These factors depend on the matrix. A change of variables counts the regular solutions, and uniqueness near the identity identifies the one used by the proof. McCullagh had previously obtained the same determinant in a permanent approximation for matrices with bounded scaled-entry moments. Its squared modulus supplies the Jacobian weight in the counting formula here. [McCullagh on the determinantal approximation](https://arxiv.org/pdf/1205.5723#page=4)

For the lower bound, keeping only the row means gives a polynomial whose roots are explicit. Rotating the remaining Gaussian noise by a common phase transfers a bound on the average logarithm of the largest root to the full matrix.

The upper bound also gives a deterministic approximation to the permanent at every mean of modulus at least <i>n</i><sup>−1/2+<i>b</i></sup>, for any fixed <i>b</i> &gt; 0. For fixed <i>b</i> and precision exponent, the number of arithmetic operations is polynomial in <i>n</i>.

A separate AI reviewer rederived the branch selection, the volume weight and the phase-averaged lower bound. The source package includes the full report, the reviewer's exact checks and a dated comparison with prior work. Human peer review and confirmation of priority remain open.
