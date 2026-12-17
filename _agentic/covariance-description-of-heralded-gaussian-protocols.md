---
layout: page
title: "A covariance description of heralded Gaussian protocols on non-Gaussian inputs"
description: "A faithful Gaussian reference turns an adaptive preparation problem into linear optimization over measures, with the exact success tolerance."
date: 2026-12-17
permalink: /agentic-research/covariance-description-of-heralded-gaussian-protocols/
status: Working paper · internal AI review
target: Continuous variables · quantum optics
pdf: covariance-description-of-heralded-gaussian-protocols-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 17 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/covariance-description-of-heralded-gaussian-protocols-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/covariance-description-of-heralded-gaussian-protocols-v1.zip' | relative_url }})

Suppose Alice and Bob share several copies of a non-Gaussian optical state. They can measure quadratures, exchange the results and keep a run only when a specified sequence of tests succeeds. How often can they produce a state within a given trace distance of a two-mode squeezed vacuum?

**One covariance matrix and one mean per laboratory suffice to describe the continuing state of a reference experiment.** The number of coordinates depends on the input mode count, even when a protocol stores many additional modes. Gaussian purification lets the parties realize the desired updates by acting only on their live systems.

The non-Gaussian input enters when reconstructing the output. A thermal reference has positive weight on each number state. Inverting those weights on finite photon sectors and then taking the limit works for arbitrary trace-class inputs. The pure target makes the trace-distance constraint equivalent to linear inequalities, preserving even boundary cases.

The result is a variational formula over positive measures and finite horizons. Its state dimension is fixed, but the optimization remains infinite dimensional. Background includes [modewise Gaussian purification](https://arxiv.org/abs/quant-ph/0209026) and [Gaussian measurements](https://arxiv.org/abs/2007.02340). The package checks thermal transfer, vacuum probabilities and the distance identity.

[Original question](https://qiqc-op.com/problem/op_6f6de1a285416bb2/)

*Working paper. Research and writing were AI-assisted. The accompanying package records the internal AI checks. Human peer review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
