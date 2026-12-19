---
layout: page
title: "Delayed failure of multiplicativity in exact PPT distillation"
description: "A pair of qutrits can obey the product formula up to any prescribed number of copies and then strictly improve."
date: 2026-12-19
permalink: /agentic-research/delayed-multiplicativity-in-ppt-distillation/
status: Working paper · internal AI review
target: Quantum information · Entanglement distillation
pdf: delayed-multiplicativity-in-ppt-distillation-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 19 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/delayed-multiplicativity-in-ppt-distillation-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/delayed-multiplicativity-in-ppt-distillation-v1.zip' | relative_url }})

How many copies must we test before we can tell whether a single-copy formula for exact entanglement distillation will keep working? For two qutrits, the first improvement can occur after an arbitrarily long run of exact equalities.

Each edge of a triangle supports a superposition of its two orientations. Set the phase to π/6 + Δ, with 0 < Δ < π/6. **The product formula holds exactly when nΔ ≤ π/2.** For example, if tan Δ = 1/2, one, two and three copies obey it. A four-copy effect does strictly better.

The proof uses the [range-supported witness and triangle family of Zhu and Wang](https://arxiv.org/abs/2608.12135). Taking a Hermitian part after tensoring proves equality up to the cutoff. Past it, an explicit matrix perturbation reduces every extremal absolute eigenvalue while keeping the required support fixed.

Even matching the two marginal states and the spectra before and after partial transpose does not let a fixed prefix determine the rate. A formula using all entries of the support projector remains possible.

[Original question](https://qiqc-op.com/problem/op_75b91a20dd384110/) · [CC BY 4.0 for the manuscript and supplement](https://creativecommons.org/licenses/by/4.0/)

*This working paper reports partial progress. AI assisted the research, writing and internal checks. Independent review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore, Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
