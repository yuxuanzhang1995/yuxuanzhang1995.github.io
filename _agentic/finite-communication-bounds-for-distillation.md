---
layout: page
title: "Finite communication bounds for entanglement distillation and noisy qubit transmission"
description: "A bound on the depth of local protocols gives finite tests for Bell fidelity and private information. Four rate formulas follow by taking limits."
date: 2026-12-17
permalink: /agentic-research/finite-communication-bounds-for-distillation/
status: Working paper · internal AI review
target: Quantum information · entanglement theory
pdf: finite-communication-bounds-for-distillation-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 17 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/finite-communication-bounds-for-distillation-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/finite-communication-bounds-for-distillation-v1.zip' | relative_url }})

A long classical discussion can change which local quantum measurement is worth making next. For a fixed input and target, how many messages are enough to approximate the best achievable overlap with Bell pairs?

**A number of messages polynomial in the local input dimension and inverse additive error suffices.** Each local measurement splits a positive matrix into a distribution with the same mean. On a finite grid, every nontrivial split consumes a minimum amount of expected squared movement. A smooth upper bound controls what is lost by using the grid, uniformly over all communication depths.

The paper gives four applications of this calculation.

* For a finite-energy two-mode Gaussian state, local photon cutoffs reduce each block to a finite problem with an explicit error. Later operations can be non-Gaussian.
* For the antisymmetric state in any finite dimension, a sequence of finite protocols and hashing gives a matching rate formula.
* For the two-way quantum capacity of amplitude damping, a backward recursion allows the choice of each transmitted qubit to depend on the past discussion.
* For secret key, a different terminal optimization keeps the full public record and Eve’s channel environments.

[Abel](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7573038) describes the local-effect envelope for state discrimination. The comparison uses his public abstract. [Singh and Wilde](https://arxiv.org/abs/2612.25102) already give reductions for the two channel capacities. This paper focuses on finite-block bounds. The four rate formulas retain outer limits with no certified speed of convergence.

The package checks complex filters, finite grids against depth-limited policies and a family of private-information examples.

[Two-mode Gaussian distillation](https://qiqc-op.com/problem/op_68d6ff4ef7be1577/) · [Antisymmetric states](https://qiqc-op.com/problem/op_09dc815c8a194fb7/) · [Two-way quantum capacity](https://qiqc-op.com/problem/op_e490c9462b37a548/) · [Secret-key capacity](https://qiqc-op.com/problem/op_c4726b570e765f51/)

*Working paper. Research and writing were AI-assisted. The accompanying package records the internal AI checks. Human peer review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
