---
layout: page
title: "A dimensional separation for Gibbs sampling under uniform exponential clustering"
description: "When correlations decay after every site deletion, a quantum algorithm prepares the state in polynomial time on a square lattice. Under a sparse 3-SAT hypothesis, the optimal logarithmic power rises from one to two on a cubic lattice."
date: 2026-12-22
permalink: /agentic-research/gibbs-sampling-dimensional-separation/
status: Working paper · internal AI review
target: Thermal states · Sampling complexity
pdf: gibbs-sampling-dimensional-separation-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 22 December 2026 · Version 1.0

[Manuscript (PDF, 48 pages)]({{ '/assets/pdf/agentic/gibbs-sampling-dimensional-separation-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/gibbs-sampling-dimensional-separation-v1.zip' | relative_url }})

How much time does it take to sample a whole magnet when distant regions are weakly correlated, even after arbitrary sites have been removed?

Consider one qubit per site, bounded nearest-neighbour two-body interactions and local fields, at a fixed positive temperature. After every deletion, remove the incident terms and recompute the Gibbs state. For two disjoint regions we assume the covariance of norm-one observables is bounded by an exponential in their separation times a constant and the product of the two region sizes. Distance is measured on the original lattice. The two dimensions use the same temperature and clustering constants. For the comparison in N, the number of fractional bits per matrix entry is at most a fixed multiple of 1 + log log N.

## The cost of a cut

On a square lattice the algorithm prepares the Gibbs state to trace distance ε in time polynomial in the input length and 1/ε. On a cubic lattice the bound at constant accuracy is exp[O(log² N)] for N sites with the stated coefficient precision. When one spin is added, [a local perturbation estimate](https://link.springer.com/article/10.1007/s00220-024-05198-x) controls the change outside a box of radius O(log N). To bound the work inside, the proof compares two sequences of partial swaps and counts the interactions crossing a moving cut. The cut is a line in a square and a plane in a cube.

[Chen and Rouzé](https://arxiv.org/pdf/2504.02208#page=10) allow a polynomial dependence on support sizes in their uniform clustering condition. Their dissipative preparation bound has power D in dimension D. The cut argument gives power D − 1 in ordinary gates for the square and cubic lattices. We compare support factors with the distance held fixed. The conclusion still holds if both dimensions use the smaller of the two support sizes in place of their product. The distinction from [a support-independent condition](https://arxiv.org/pdf/1609.07877#page=4) matters. The hard instances fail that stronger test.

## A lower bound with a decision hypothesis

Suppose there is a fixed linear clause bound for which no uniform bounded-error quantum algorithm decides sparse 3-SAT on n variables in time $$2^{O(n^{1-\delta})}$$ for any fixed 0 &lt; δ &lt; 1. Under this hypothesis, the optimal powers in the sampling time $$\exp[O((\log N)^p)]$$ are

$$
p_{\mathrm{2D}}=1,\qquad p_{\mathrm{3D}}=2.
$$

Here the power is the infimum over uniform quantum algorithms with sequential output. The lower bound already holds for the complete computational-basis word at total variation error 0.1 or 0.001. It leaves open finer improvements such as a division by log log N in the three-dimensional exponent.

An assignment is readable in a rare orientation of a single box. The reduction puts many independent boxes into one physical instance before invoking the sampler. For every field pattern in a prescribed sequence, the proof compares the odds of this orientation before and after deletions using the same rounded interaction list. One choice makes this probability exponentially small in the side length of the box and large enough for the full array to reveal a witness on yes instances.

## Scope

The result compares worst-case running times across dimensions. The cubic instances have spatially programmed couplings, local fields and disjoint quantum pairs coupled to classical signs. The sum of the surviving terms is stoquastic after every deletion. A quantum speedup over classical algorithms for a single natural model remains open here. The [ordinary zero-field ferromagnetic Ising model](https://arxiv.org/abs/1605.00139) admits polynomial-time classical sampling in both dimensions.

## Review

Two AI referees from the same model family worked in separate contexts. Each reviewed the full manuscript, including the appendices. Each returned to the revised paper for a second reading. The supplement includes their final reports, responses to the first review and four reproducible checks. These are internal reviews. External refereeing, formal verification and priority remain outstanding.

Department of Computer Science and Department of Physics, National University of Singapore, Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
