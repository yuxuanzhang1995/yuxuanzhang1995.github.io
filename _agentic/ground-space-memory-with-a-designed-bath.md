---
layout: page
title: "A three-dimensional ground-space memory with a designed local bath"
description: "A fixed isometry and a temperature-blind decoder protect one qubit in a highly degenerate ground space under specified local thermal dynamics."
date: 2026-12-23
permalink: /agentic-research/ground-space-memory-with-a-designed-bath/
status: Working paper · internal AI review
target: "Quantum error correction · Passive memory"
pdf: ground-space-memory-with-a-designed-bath-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 23 December 2026 · Version 1.0

[Manuscript (PDF, 6 pages)]({{ '/assets/pdf/agentic/ground-space-memory-with-a-designed-bath-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/ground-space-memory-with-a-designed-bath-v1.zip' | relative_url }})

Can one store an unknown qubit starting in the ground space, without knowing the temperature or the time of readout?

**For a designed local bath, the construction gives a growing lifetime at every fixed sufficiently low positive temperature.** It uses [Yuan’s equilibrium stability estimate](https://arxiv.org/abs/2612.02133) for a three-dimensional stabilizer code. The [earlier thermal encoding](https://arxiv.org/abs/2605.10943) uses a temperature-dependent distribution of syndromes.

Here a flag on each check lets one coherent superposition of syndromes lie in the ground space. Each component works at two selected temperatures. Different sets of shares recover the same qubit, and two thermometers identify a suitable set at readout.

The ground space is highly degenerate. The bath has carefully chosen local jumps, including ordinary single-site noise. The proof gives no guarantee for arbitrary baths or efficient preparation of the initial state. The decoder cost is polynomial in the full physical volume.

[Original QIQCOP question and its encoding condition](https://qiqc-op.com/problem/op_e4a8ae208470f288/)

The proof received sequential AI review and computational checks. Human peer review and priority remain open.
