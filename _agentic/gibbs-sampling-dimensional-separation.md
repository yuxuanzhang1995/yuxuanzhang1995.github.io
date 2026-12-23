---
layout: page
title: "A dimensional separation for Gibbs sampling under uniform exponential clustering"
description: "A cut through a square is a line. A cut through a cube is a plane. This change in geometry explains a conditional separation in the cost of sampling a whole magnet."
date: 2026-12-22
permalink: /agentic-research/gibbs-sampling-dimensional-separation/
status: Working paper · internal AI review
target: Thermal states · Sampling complexity
pdf: gibbs-sampling-dimensional-separation-v1-1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · Version 1.1 · 23 December 2026

[Manuscript (PDF, 49 pages)]({{ '/assets/pdf/agentic/gibbs-sampling-dimensional-separation-v1-1.pdf' | relative_url }}) · [Source, checks and review history (ZIP)]({{ '/assets/code/agentic/gibbs-sampling-dimensional-separation-v1-1.zip' | relative_url }})

Why might a cube be harder to sample than a square under the same bound on correlation length? Imagine adding a spin to a magnet. The correlation bound tells us how far away the change becomes negligible. The dimension tells us how many bonds cross a cut through the region we have to repair.

<figure style="margin:1.4rem 0;">
  <a href="{{ '/assets/img/agentic/gibbs-sampling-dimensional-separation-geometry-v1-1.png' | relative_url }}" aria-label="Enlarge the diagram of the cut and the magnetic tubes">
    <img src="{{ '/assets/img/agentic/gibbs-sampling-dimensional-separation-geometry-v1-1.png' | relative_url }}" alt="A square of side five has five bonds across a straight cut. A cubic patch has twenty-five. A chain can break at one bond, while a transverse wall wraps around a tube. A square array of tubes carries many bits through the cube." style="display:block;width:100%;height:auto;background:#fff;">
  </a>
  <figcaption style="font-size:0.92em;line-height:1.5;margin-top:.65rem;"><strong>Figure 1.</strong> Orange marks the crossing bonds in A and the domain walls in B. Each square in the end view is one tube carrying one logical variable. Select the figure to enlarge it.</figcaption>
</figure>

## A line or a plane

Take a square or cubic patch with five sites along each side. A flat cut crosses five bonds in the square and twenty-five in the cube. Exchanging one side of the cut between two copies leaves every bond with both endpoints exchanged intact in the other copy. Only the crossing bonds change. The two copies are used in the proof. The algorithm works on one system with fresh ancillas.

At fixed global accuracy, [a local perturbation estimate](https://link.springer.com/article/10.1007/s00220-024-05198-x) gives a patch width of order log N. The cost bound grows exponentially in the number of bonds across the cut. This gives polynomial-time quantum preparation on the square and exp[O(log² N)] time on the cube. These are algorithmic bounds. The relaxation time of a real magnet depends on its dynamics.

## How the cubic construction uses that plane

A single disagreeing bond can separate two domains in a chain. The cubic construction represents each logical bit on the surface of a capped magnetic tube. In the strongly coupled regime a domain wall that wraps around a tube must cut many bonds. A width proportional to log L suffices to suppress these extended defects in a box of side L. A square cross section then has room for order L² / log² L routes. Different pairs can meet at different heights.

Control spins usually keep most tube bonds weak. An orientation in which the tubes transmit has probability exponentially small in L. A sampler with constant error could miss that event in a single box. The reduction puts many independent boxes in one lattice. In a satisfiable instance the chance that at least one box reveals a checkable low-energy word approaches one. The sampler has one error allowance for the whole output. The proof controls the odds of the rare orientation under arbitrary deletions with the same rounded interactions.

## What is held fixed

Consider one qubit per site, bounded nearest-neighbour two-body interactions and local fields, at a fixed positive temperature. After every deletion, remove the incident terms and recompute the Gibbs state. For two disjoint regions we assume the covariance of norm-one observables is bounded by an exponential in their separation times a constant and the product of the two region sizes. Distance is measured on the original lattice. The two dimensions use the same temperature and clustering constants. For the comparison in N, the number of fractional bits per matrix entry is at most a fixed multiple of 1 + log log N.

[Chen and Rouzé](https://arxiv.org/pdf/2504.02208#page=10) allow a polynomial dependence on support sizes in their uniform clustering condition. Their dissipative preparation bound has power D in dimension D. The cut argument gives power D − 1 in ordinary gates for the square and cubic lattices. This comparison of support factors holds the distance fixed. The conclusion still holds if both dimensions use the smaller of the two support sizes in place of their product. The distinction from [a support-independent condition](https://arxiv.org/pdf/1609.07877#page=4) matters. The hard instances fail that stronger test.

## A lower bound with a decision hypothesis

Suppose there is a fixed linear clause bound for which no uniform bounded-error quantum algorithm decides sparse 3-SAT on n variables in time $$2^{O(n^{1-\delta})}$$ for any fixed 0 &lt; δ &lt; 1. Under this hypothesis, the optimal powers in the sampling time $$\exp[O((\log N)^p)]$$ are

$$
p_{\mathrm{2D}}=1,\qquad p_{\mathrm{3D}}=2.
$$

Here the power is the infimum over uniform quantum algorithms with sequential output. The lower bound already holds for the complete computational-basis word at total variation error 0.1 or 0.001. It leaves open finer improvements such as a division by log log N in the three-dimensional exponent.

## Scope

The result compares worst-case running times across dimensions. The cubic instances have spatially programmed couplings, local fields and disjoint quantum pairs coupled to classical signs. The sum of the surviving terms is stoquastic after every deletion. A quantum speedup over classical algorithms for a single natural model remains open here. The [ordinary zero-field ferromagnetic Ising model](https://arxiv.org/abs/1605.00139) admits polynomial-time classical sampling in both dimensions.

## Versions and review

**Version 1.1 · 23 December 2026.** The introduction now explains the geometry and the rare orientation together. Figure 1 is new. The statements, proofs and bibliography are unchanged. The revised text and figure were checked against the argument, and the four programs were rerun.

**Version 1.0 · 22 December 2026.** Two AI readers from the same model family worked in separate contexts and each read the full paper twice, including the appendices. Their reports refer to this first version. External peer review and priority remain unconfirmed.

[Original manuscript]({{ '/assets/pdf/agentic/gibbs-sampling-dimensional-separation-v1.pdf' | relative_url }}) · [Original source and review reports]({{ '/assets/code/agentic/gibbs-sampling-dimensional-separation-v1.zip' | relative_url }})

Department of Computer Science and Department of Physics, National University of Singapore, Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
