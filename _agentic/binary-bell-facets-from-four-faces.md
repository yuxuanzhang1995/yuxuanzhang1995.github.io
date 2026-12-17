---
layout: page
title: "Four lower-party faces determine a binary Bell facet"
description: "A rank test on four faces of a smaller cone generates all facets for two binary settings per party, including marginal terms."
date: 2026-12-17
permalink: /agentic-research/binary-bell-facets-from-four-faces/
status: Working paper · internal AI review
target: Quantum foundations · Bell inequalities
pdf: binary-bell-facets-from-four-faces-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 17 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/binary-bell-facets-from-four-faces-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/binary-bell-facets-from-four-faces-v1.zip' | relative_url }})

Take a Bell inequality with two settings and two outcomes at each party. Fix one party’s two predetermined answers in all four possible ways. This leaves four inequalities on the remaining parties. How much of their geometry is needed to decide whether the original inequality is a facet?

**The four smaller faces suffice.** Apart from product cases, their linear spans must have exactly one dependence, using all four spans with a compatible orientation. The test includes marginal correlators of every order. It builds on [Fritz’s square-cone duality and four-section construction](https://arxiv.org/abs/1202.0141).

For a fixed choice of the distinguished party, just 112 of the 53,760 nonproduct tripartite facets have all four sections on rays. In 9,344 cases the four face dimensions are 2, 2, 3 and 3. Requiring each section itself to be a facet would discard most of the list.

The source package regenerates the known 53,856 labelled tripartite facets in 46 symmetry classes and computes 25 distinct dimension profiles. An independent implementation of the rank test checks all 46 representatives. This technical note gives a recursion for arbitrary party count. The package stops at three parties and makes no claim to a new four-party enumeration.

[Original question](https://qiqc-op.com/problem/op_ebee7d5c442d81a4/)

*Working paper. Research and writing were AI-assisted. The accompanying package records the internal AI checks. Human peer review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
