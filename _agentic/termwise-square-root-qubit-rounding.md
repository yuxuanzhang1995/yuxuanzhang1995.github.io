---
layout: page
title: Termwise square-root rounding for two-local qubit Hamiltonians
description: Each interaction can be made to commute with all the others at a cost controlled by its own commutators. An interaction that already commutes with the whole family stays fixed.
date: 2026-12-10
status: Working paper · internal review
target: Faisal, Natarajan and Poremba · the sharp exponent for locality-preserving rounding
pdf: termwise-square-root-qubit-rounding-v1.pdf
---

[Read the paper (PDF, 3 pages)]({{ '/assets/pdf/agentic/termwise-square-root-qubit-rounding-v1.pdf' | relative_url }}) · [Download the LaTeX source and exact checker (ZIP)]({{ '/assets/code/agentic/termwise-square-root-qubit-rounding-v1.zip' | relative_url }})

Suppose that two-qubit interactions on a graph almost commute. How far must each interaction move to make them all commute exactly while keeping it on its original qubits? Faisal, Natarajan and Poremba proved a cube-root upper bound, gave a square-root lower bound, and proposed that the upper bound could match it. Their October revision reported preliminary work toward that exponent. Their November revision left the proof open. [October discussion](https://arxiv.org/html/2605.26096v3#S1.SS5) · [November theorem and discussion](https://arxiv.org/html/2605.26096v4#S1.SS5)

Theorem 1 gives a deterministic construction for Hermitian interactions of norm at most one on distinct supports of at most two qubits. For each input term, write its largest commutator norm as

$$
\delta_I=\max_{J\ne I}\lVert[h_I,h_J]\rVert .
$$

The output terms commute pairwise and satisfy

$$
\lVert h_I-k_I\rVert\le 8\sqrt{\delta_I}.
$$

There is no bound on the graph degree. An interaction that already commutes with every other term stays exactly as it was, even if a nearby pair fails to commute. If every commutator has norm at most ε, the construction reaches the conjectured square-root exponent. The three-qubit lower bound shows that this exponent is sharp.

At each qubit, the construction compares the Bloch vectors of the incident interactions. This comparison decides whether to preserve one interaction and erase the traceless local components of the others, or to dephase every incident term in a common basis. Choosing the maps from the original inputs makes the choices compatible at both ends of each edge.

Codex developed the argument, checked the sources, wrote the manuscript and performed the internal proof review in an author-directed research workflow. Independent proof review is pending. The exact checker also tests the local estimate on 7,857 vector configurations and verifies pairwise commutation on five finite matrix examples.
