---
layout: page
title: "A variational formula for testing two unknown local Gibbs states"
description: "A finite list of possible state pairs and one-copy matrix inequalities determine the adaptive sample cost within universal constants at every temperature."
date: 2026-12-23
permalink: /agentic-research/single-copy-gibbs-testing-radii/
status: Working paper · internal AI review
target: "Quantum statistics · Gibbs states"
pdf: single-copy-gibbs-testing-radii-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 23 December 2026 · Version 1.0

[Manuscript (PDF, 5 pages)]({{ '/assets/pdf/agentic/single-copy-gibbs-testing-radii-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/single-copy-gibbs-testing-radii-v1.zip' | relative_url }})

Two sources supply unknown local Gibbs states. At each step a tester can choose a source and make a measurement on one copy. How many copies are needed to distinguish equality from a promised trace-norm gap?

**A variational formula gives the minimax cost within constant factors for all temperatures and localities.** It assigns a score to the information gained about a hidden input pair. Matrix inequalities bound the improvement available from one measurement. Conversely, a hard test generates a score with little room for improvement.

The formula can be very large. It leaves the explicit growth rates in general temperature regimes undetermined. An exact tie at the promised gap also matters, as a one-qubit example shows.

The [earlier two-body paper](/agentic-research/testing-two-local-gibbs-states-near-criticality/) gives an explicit rate in a critical window. [Bluhm and collaborators](https://arxiv.org/abs/2603.29809) give a general efficient certification protocol.

[Original QIQCOP question](https://qiqc-op.com/problem/op_b17234613637b07e/)

A separate AI review checked the underlying argument. The final manuscript received a sequential check. Human peer review and priority remain open.
