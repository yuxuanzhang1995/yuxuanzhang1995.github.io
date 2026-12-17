---
layout: page
title: "Distributed compression of pure-state ensembles by complementary channels"
description: "A Gram matrix records how much coherence hidden labels require from two independent encoders."
date: 2026-12-17
permalink: /agentic-research/distributed-compression-and-label-gram-matrices/
status: Working paper · internal AI review
target: Quantum information · source coding
pdf: distributed-compression-and-label-gram-matrices-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 17 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/distributed-compression-and-label-gram-matrices-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/distributed-compression-and-label-gram-matrices-v1.zip' | relative_url }})

Two senders each hold part of an unknown pure signal. They encode their shares separately, and a common receiver tries to reconstruct the signal. Neither sender sees the classical label. Which pairs of quantum communication rates suffice?

**The decoder can be eliminated from the rate criterion.** For each sender, specify a channel to the system left behind. The entropy of its complementary output gives the cost of the message. A matrix of inner products between the possible signals controls whether a common decoder can recover them with high average fidelity.

For orthogonal signals the receiver may learn the label, and the off-diagonal target blocks vanish. For nonorthogonal signals the corresponding inner products constrain what can leak into the discarded systems. The proof allows the receiver to leave a different auxiliary state for each signal.

The resulting criterion is necessary and sufficient through a sequence of finite optimizations. The block size still tends to infinity. A uniform spectral tail estimate allows the decoding error to vanish arbitrarily slowly. See [Ahn, Doherty, Hayden and Winter](https://arxiv.org/abs/quant-ph/0403042) for earlier source models and results.

The package compares the matrix formulas with direct channel dilations on complex-valued inputs and checks that dropping a transpose changes the answer.

[Original question](https://qiqc-op.com/problem/op_396109643100aaca/)

*Working paper. Research and writing were AI-assisted. The accompanying package records the internal AI checks. Human peer review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
