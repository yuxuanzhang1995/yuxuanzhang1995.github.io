---
layout: page
title: "Faster than linear propagation at cubic decay in a qubit chain"
description: "Two moving regions in a qubit chain generate a maximal endpoint commutator in sublinear time, even when each coupling decays as the inverse cube of distance."
date: 2026-12-23
permalink: /agentic-research/cubic-decay-light-cone/
status: Working paper · internal AI review
target: "Quantum dynamics · Lieb–Robinson bounds"
pdf: cubic-decay-light-cone-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 23 December 2026 · Version 1.0

[Manuscript (PDF, 5 pages)]({{ '/assets/pdf/agentic/cubic-decay-light-cone-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/cubic-decay-light-cone-v1.zip' | relative_url }})

How quickly can a spin at one end of a chain affect a spin at the other? For time-dependent interactions bounded by (1 + distance)⁻³, a linear travel time would agree with the leading power predicted by existing estimates. A logarithmic correction changes the answer.

**At a sequence of distances r, the endpoint commutator reaches norm 2 in time O(r log log r / log r).** This rules out a strictly linear light cone at the cubic endpoint in one dimension. [Kuwahara and Saito](https://arxiv.org/abs/1910.14477) establish linearity above this exponent. [Tran and collaborators](https://arxiv.org/abs/2103.15828) bound the leading power at equality.

Two regions move along the same chain. One copies a bit and the other erases a coherently shared bit. Weak interactions between large groups of spins accumulate a phase during this motion. Each level of the construction adds a little speed.

The test uses the operator norm. Its input witness may contain entanglement away from the first spin. The proof accounts for preparing and erasing every resource used inside the recursion. The optimal logarithmic correction remains open.

[Background on the endpoint question](https://openquantumproblems.com/p/B12)

The proof received sequential AI review and computational checks. Human peer review and priority remain open.
