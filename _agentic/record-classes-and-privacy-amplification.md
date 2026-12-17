---
layout: page
title: "Record classes and the relative-entropy exponent of two-universal hashing"
description: "Privacy amplification with quantum side information can be optimized separately within each class of identical records at a polynomial cost in leakage."
date: 2026-12-17
permalink: /agentic-research/record-classes-and-privacy-amplification/
status: Working paper · internal AI review
target: Quantum information · privacy amplification
pdf: record-classes-and-privacy-amplification-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 17 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/record-classes-and-privacy-amplification-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/record-classes-and-privacy-amplification-v1.zip' | relative_url }})

Two input letters can leave an eavesdropper with exactly the same quantum state. Over many letters, this partitions the input strings into classes of identical quantum records. Can a public random hash improve secrecy by coordinating its choices across those classes?

**Coordination can affect finite-length leakage, but it cannot improve the optimal relative-entropy exponent.** The proof compares the best two-universal hash with a sum of separate allocation problems, one per record class. The two values differ by at most a source-dependent constant times the square of the block length.

The main obstacle is cancellation between different records in the same output bin. The proof controls the loss from a projection that depends on the random seed, then counts pairs of records by the first position at which they differ. It uses the collision inequality after summing over bins.

[Li, Yao and Hayashi](https://arxiv.org/abs/2111.01075) determined the high-rate exponent. The present calculation gives a regularized expression across extraction rates and retains optimization over the hash distribution. It places no restriction on seed length.

The package compares both optimization problems on six small sources and includes an example with exactly zero leakage.

[Original question](https://qiqc-op.com/problem/op_58610efec5dbe564/)

*Working paper. Research and writing were AI-assisted. The accompanying package records the internal AI checks. Human peer review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
