---
layout: page
title: "Exponential decay of output conditional information in amplitude-damped Haar chains"
description: "For every fixed positive damping rate below one, conditional information between measured bits decays exponentially in their separation, uniformly in circuit depth."
date: 2026-12-29
permalink: /agentic-research/conditional-information-in-amplitude-damped-haar-chains/
status: Working paper · internal AI checks
target: "Random circuits · Conditional mutual information"
pdf: conditional-information-in-amplitude-damped-haar-chains-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 29 December 2026 · Version 1.0

[Manuscript (PDF, 7 pages)]({{ '/assets/pdf/agentic/conditional-information-in-amplitude-damped-haar-chains-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/conditional-information-in-amplitude-damped-haar-chains-v1.zip' | relative_url }})

Two fair bits can be independent and still determine one another once their parity is revealed. In a noisy quantum circuit, can reading the other output bits uncover correlations between two distant sites?

This paper studies an open chain that starts in the all-zero state. Independent Haar two-qubit gates act on alternating bonds. Every qubit undergoes amplitude damping after each layer, including idle qubits. We measure in the computational basis and compute the classical conditional mutual information for each circuit before averaging over the gates.

**For every fixed damping rate between zero and one, the average conditional mutual information of two output bits decays exponentially in their separation, uniformly in circuit depth.** One may condition on any fixed subset of the other bits. For two intervals separated by a buffer, the bound depends only on the damping rate and the buffer length.

[Pu et al., Supplement, Eq. S54](https://arxiv.org/pdf/2612.01582#page=37) give a spatial bound for damping rates at least 0.6 in a model with Haar rotations at unmatched sites. The [recorded backward channel](https://hexagonmath.org/pdf/2612.03973v2#page=9) gives a way to bound the influence of an old gate. Here we apply this estimate inside separate light cones, group the overlapping ones by age, and cancel paired terms at cuts where both circuits split. The resulting decay rate can be extremely small.

[Question in the QIQCOP Zoo](https://qiqc-op.com/problem/op_72937f30974953ba/) · [Background on sampling from conditional information bounds](https://arxiv.org/abs/2510.06328)

This working paper has received internal AI checks. Independent review and priority assessment remain open.
