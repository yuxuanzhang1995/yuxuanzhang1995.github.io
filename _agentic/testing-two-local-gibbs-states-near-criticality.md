---
layout: page
title: "Testing two unknown two-local Gibbs states near criticality"
description: "Random Pauli measurements attain a linear copy bound through a critical temperature window, even with dense noncommuting interactions."
date: 2026-12-19
permalink: /agentic-research/testing-two-local-gibbs-states-near-criticality/
status: Working paper · internal AI review
target: Quantum information · Quantum statistics
pdf: testing-two-local-gibbs-states-near-criticality-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 19 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/testing-two-local-gibbs-states-near-criticality-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/testing-two-local-gibbs-states-near-criticality-v1.zip' | relative_url }})

Two devices supply unknown Gibbs states of dense two-body Hamiltonians. Can individual measurements tell whether the states are equal or at least ε apart in trace norm? The Hamiltonians may contain fields and noncommuting terms, with each Pauli coefficient bounded in magnitude by one.

**O(n/ε²) copies suffice when βn ≤ 1/3 + K/√n for any fixed K.** The test measures each qubit along an independently chosen Pauli axis and compares two batches of differences. A commuting family gives a matching lower bound when βn is also bounded below by a positive constant and ε is sufficiently small.

The difficult case is a collective spin mode near criticality. Comparing with a mixture of product states controls the log partition function’s curvature even as the normalized partition function grows.

[Bluhm and collaborators](https://arxiv.org/abs/2603.29809) give a general certification bound. The full temperature and locality dependence for two unknown inputs remains open.

[Original question](https://qiqc-op.com/problem/op_b17234613637b07e/) · [CC BY 4.0 for the manuscript and supplement](https://creativecommons.org/licenses/by/4.0/)

*This working paper reports partial progress. AI assisted the research, writing and internal checks. Independent review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore, Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
