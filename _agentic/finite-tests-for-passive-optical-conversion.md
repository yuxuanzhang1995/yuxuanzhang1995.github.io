---
layout: page
title: "Finite tests for adaptive conversion by passive linear optics"
description: "A polynomial upper bound on every measurement history can certify a finite-block conversion error even when the optical protocol has no prescribed depth."
date: 2026-12-17
permalink: /agentic-research/finite-tests-for-passive-optical-conversion/
status: Working paper · internal AI review
target: Continuous variables · quantum optics
pdf: finite-tests-for-passive-optical-conversion-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 17 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/finite-tests-for-passive-optical-conversion-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/finite-tests-for-passive-optical-conversion-v1.zip' | relative_url }})

A detector can remove a tiny fraction of a light beam, and the next beam splitter can depend on its reading. A limit on the number of such steps risks excluding the best conversion strategy. How can one bound the benefit of continuing?

**At a fixed photon cutoff, the optimal expectation of a finite output test can be bracketed to any prescribed accuracy.** The lower search tries successively deeper protocols. The upper search looks for a polynomial that bounds every stopping payoff and whose expected value can only decrease after a measurement.

The key estimate tracks how much of the input amplitude each tap removes. Its total squared size is bounded along every history. A suitable choice of phase makes both the drift and the second moment of the update small enough to share that budget. This lets a single polynomial inequality cover arbitrarily many weak measurements. Every outcome contributes to the deterministic output.

Applied to finite-energy states, the tests give a formula for the asymptotic conversion rate through limits of finite calculations. The proof gives no stopping time for the rate limit and the individual searches may be expensive. The [resource bounds of Ferrari and collaborators](https://arxiv.org/abs/2010.00044) provide complementary information.

The package checks 35 two-mode coefficient identities using exact fractions and rejects the same examples with a tap removed.

[Original question](https://qiqc-op.com/problem/op_dc53476a203c535b/)

*Working paper. Research and writing were AI-assisted. The accompanying package records the internal AI checks. Human peer review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
