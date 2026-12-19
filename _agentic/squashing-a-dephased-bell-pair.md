---
layout: page
title: "Strict dimension bounds for squashing a dephased Bell pair"
description: "Each extra dimension of the conditioning register strictly lowers the optimum for a mixed entangled Bell pair."
date: 2026-12-19
permalink: /agentic-research/squashing-a-dephased-bell-pair/
status: Working paper · internal AI review
target: Quantum information · Entanglement measures
pdf: squashing-a-dephased-bell-pair-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 19 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/squashing-a-dephased-bell-pair-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/squashing-a-dephased-bell-pair-v1.zip' | relative_url }})

How much does one extra conditioning dimension buy in the definition of squashed entanglement? For a dephased Bell pair with nonzero imperfect coherence, **every additional dimension strictly improves the optimum**.

[Ahmed and Smith](https://arxiv.org/abs/2609.14031v2) established nonattainment by comparing dimensions d and 3d + 2. The argument here compares d and d + 1 directly. If the purifying complement is also limited to e dimensions, strict improvement continues precisely while d < 2e.

An independent entropy bound and explicit qubit extensions enclose the value at Bell weights (0.9, 0.1) between **0.666966 and 0.692754 ebits**. The source package includes a calculator for four rational probabilities.

A decrease between consecutive cutoffs gives a lower bound on the remaining error. A certified algorithm that achieves every requested tolerance for general Bell-diagonal states remains open.

[Original question](https://qiqc-op.com/problem/op_64e58085fa92c1a8/) · [CC BY 4.0 for the manuscript and supplement](https://creativecommons.org/licenses/by/4.0/)

*This working paper reports partial progress. AI assisted the research, writing and internal checks. Independent review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore, Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
