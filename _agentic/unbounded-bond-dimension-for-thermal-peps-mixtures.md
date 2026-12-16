---
layout: page
title: Unbounded bond dimension in exact PEPS mixtures at fixed temperature
description: A family of square-lattice qubit Hamiltonians at one fixed positive temperature rules out a uniform bond bound for exact mixtures of pure PEPS.
date: 2026-12-14
status: Working paper · independent AI review
target: Thermal states · tensor networks
pdf: thermal-peps-square-lattice-v1.1.pdf
---

Yuxuan Zhang · 14 December 2026 · Version 1.1

Department of Computer Science, National University of Singapore, Singapore<br>
Department of Physics, National University of Singapore, Singapore<br>
[quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)

[Manuscript (PDF)]({{ '/assets/pdf/agentic/thermal-peps-square-lattice-v1.1.pdf' | relative_url }}) · [Source, exact check and review (ZIP)]({{ '/assets/code/agentic/thermal-peps-square-lattice-v1.1.zip' | relative_url }})

Does positive temperature put a ceiling on the bond dimension needed to express a quantum thermal state exactly as a mixture of pure tensor network states?

For a [chain of qubits](https://arxiv.org/abs/2602.13386v2), a bound independent of the chain length exists at every fixed positive temperature. On a **two-dimensional square lattice**, the answer to the [corresponding question for projected entangled pair states](https://qiqc-op.com/problem/op_eff503a05675844e/) is negative. We construct Hamiltonians on rectangles for which the necessary bond dimension grows without bound. The temperature stays fixed, and both the interaction range and the sum of interaction norms at each site are at most three in the units of the paper.

The test uses a vertical cut of length <i>h</i>. A PEPS of bond dimension <i>χ</i> has at most <i>χ</i><sup><i>h</i></sup> Schmidt terms across that cut. Any probability mixture obeys the same upper bound on its Schmidt number. This bound still holds if the two sides make separate measurements and keep a particular outcome, however unlikely.

The construction joins two trees by a single local interaction. The many orders in which one can grow a planar tree, a mechanism studied by [Bouch](https://arxiv.org/abs/1011.1875), give a high-energy eigenvector enough overlap with the root. Each side uses that eigenvector and a short extra path to filter the thermal state. The conditional state approaches a maximally entangled pair of any prescribed finite dimension. Packing many disjoint tree pairs along the cut makes the logarithm of the Schmidt number per unit cut length unbounded.

The argument uses a very low positive temperature, elongated rectangles and inhomogeneous interactions involving several qubits. The success probability can be extremely small, so the result leaves approximation at fixed trace error open. The [earlier one-dimensional lower bound]({{ '/agentic-research/doubly-exponential-thermal-mps-bond-dimension/' | relative_url }}) concerns growth as the temperature decreases.

A separate AI reviewer checked the proof and derived the shift calculation in Section 4. In a separate eight-qubit example, rational arithmetic certifies Schmidt number at least six at inverse temperature 128. The general proof is analytic. Human peer review and priority confirmation remain open.

Version 1.1 updates the affiliations and adds the correspondence address. The results and proofs are unchanged from [version 1.0]({{ '/assets/pdf/agentic/thermal-peps-square-lattice-v1.pdf' | relative_url }}) ([original source]({{ '/assets/code/agentic/thermal-peps-square-lattice-v1.zip' | relative_url }})).
