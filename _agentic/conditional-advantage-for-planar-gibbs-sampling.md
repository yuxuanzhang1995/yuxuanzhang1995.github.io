---
layout: page
title: "A conditional sampling advantage for labelled square-grid Ising models"
description: "With the same public circuit labels for both samplers, a conditional separation survives bounded nearest-neighbor interactions and fixed temperature."
date: 2026-12-23
permalink: /agentic-research/conditional-advantage-for-planar-gibbs-sampling/
status: Working paper · internal AI review
target: "Sampling complexity · Statistical mechanics"
pdf: conditional-advantage-for-planar-gibbs-sampling-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 23 December 2026 · Version 1.0

[Manuscript (PDF, 7 pages)]({{ '/assets/pdf/agentic/conditional-advantage-for-planar-gibbs-sampling-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/conditional-advantage-for-planar-gibbs-sampling-v1.zip' | relative_url }})

Suppose a public quantum circuit can produce the unique string accepted by a verifier, but no efficient classical algorithm can reliably do so on every promised instance. Can that advantage survive the thermal noise of a two-dimensional Ising model?

**Under this search assumption, a square-grid construction separates quantum preparation from classical sampling of the whole spin configuration.** Both algorithms see the verifier and the quantum circuit. The interactions are diagonal, with bounded strength and fixed temperature.

Each logical spin occupies a square. Well-separated spins on its boundary carry the phase to neighboring squares. A uniform estimate includes unlikely boundary strings. When the requested precision is unusually high, an additional rejection step removes the residual approximation error.

The result concerns labelled instances and a stated complexity assumption. It gives no unconditional advantage for generic Ising models. [Rajakumar and Watson](https://arxiv.org/abs/2408.01516) obtain a different constant-locality separation.

The proof received sequential AI review and computational checks. Human peer review and priority remain open.
