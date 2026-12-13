---
layout: page
title: The exact thermal MPS bond dimension of one-dimensional free-fermion chains
description: One exact ensemble works across every cut. An exponentially weak link attains the matching lower bound.
date: 2026-12-11
status: Working paper · independent AI review
target: Thermal states · matrix product states
pdf: thermal-mps-free-chains-v1.pdf
---

Yuxuan Zhang · 11 December 2026

[Manuscript (PDF)]({{ '/assets/pdf/agentic/thermal-mps-free-chains-v1.pdf' | relative_url }}) · [Source, independent checks and review (ZIP)]({{ '/assets/code/agentic/thermal-mps-free-chains-v1.zip' | relative_url }})

**Update, 13 December 2026.** A [follow-up on interacting chains]({{ '/agentic-research/doubly-exponential-thermal-mps-bond-dimension/' | relative_url }}) proves a doubly exponential worst-case lower bound. The single exponential law here applies to the free-fermion class.

At a fixed temperature, how entangled must the individual states in a mixture be to reproduce a thermal spin chain **exactly**? For open qubit chains whose Jordan–Wigner Hamiltonian is even, nearest-neighbor and quadratic, the worst-case answer is a matrix product state bond dimension of **exp(Θ(<i>β</i>))**, where <i>β</i> is inverse temperature. The upper bound is uniform in chain length and allows nonuniform couplings and pairing.

The upper bound uses three layers of filters on intervals of order <i>β</i> sites. What remains after removing the filters is a separable thermal state by a theorem of Putterman, Zlokapa and Cotler. Acting on its product states with the same filters produces one ensemble. Every state in it obeys the bound at every cut. [High-temperature separability theorem](https://arxiv.org/html/2607.28536v2)

The lower bound occurs in a number-conserving chain of 2<i>L</i> sites. Its middle hopping has strength exp(−10<i>L</i>). At <i>β</i> = 320<i>L</i>, deleting that bond changes the Gibbs state by at most 2<i>β</i> exp(−10<i>L</i>) in trace norm. Yet its Schmidt number across the middle is exactly 2<sup><i>L</i></sup>, the largest value possible. Thus every exact ensemble must contain a vector of full Schmidt rank there. A local filter proves this by extracting overlap greater than 1 − 2<sup>−<i>L</i></sup> with a maximally entangled state.

For arbitrary interacting spin chains, earlier work gives ensembles whose bond dimension is independent of length at any fixed positive temperature. Its temperature estimate is double exponential. This paper left open whether exp(<i>Cβ</i><sup><i>a</i></sup>) suffices for that broader class. The weak-link example here already requires <i>a</i> ≥ 1 in any bound of that form. [Bakshi, Choi and Pilatowsky-Cameo](https://arxiv.org/html/2602.13386v2) · [Pilatowsky-Cameo et al.](https://arxiv.org/html/2609.35973v1)

A separate AI reviewer reconstructed the common ensemble and the lower-bound witness, including every particle-number sector in the proof. The accompanying checks include exact four-spin identities and high-precision spin calculations. Human peer review and priority confirmation remain open.
