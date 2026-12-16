---
layout: page
title: Controlled gates at fixed Pauli period in the Clifford hierarchy
description: An order-four permutation in the third level can reach arbitrarily high finite levels when one control qubit is added.
date: 2026-12-16
status: Working paper · independent AI review
target: Quantum circuits · Clifford hierarchy
pdf: controlled-hierarchy-fixed-period-v1.pdf
---

Yuxuan Zhang · 16 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/controlled-hierarchy-fixed-period-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/controlled-hierarchy-fixed-period-v1.zip' | relative_url }})

Suppose a quantum gate becomes the identity after four applications. How far up the Clifford hierarchy can it go when we add a single control qubit?

**There is no uniform ceiling, even for a target in the third level.** The construction uses a selector qubit and two rings of wires. The selector chooses between two permutations. The relative permutation of the two branches is an involution, so the target sits in level three. After squaring the branches separately, their relative permutation shifts the two rings in opposite directions. Doubling the ring length raises the level of this square by one.

The outer control exposes the square through two Pauli conjugations. With nine target qubits the construction already reaches at least level six after control. The controlled gate and all Paulis belong to a finite group whose order is a power of two. Its central series proves that the controlled gate lies at a finite level.

[Xu and Wang](https://arxiv.org/abs/2602.22201) asked what happens when the target can lie above the Clifford group. Under the [catalog's phase convention](https://qiqc-op.com/problem/op_e432fc5ff73e63be/), the Pauli period is the least nonnegative integer <i>m</i> for which the 2<sup><i>m</i></sup>-th power is a Pauli. For an allowed target level <i>k</i> ≥ 3, the maximum is 2 at period zero and <i>k</i> + 1 at period one. At every fixed period from two onwards it grows without bound as the number of target qubits increases.

For any fixed number of qubits the paper also gives a terminating algorithm for the exact maximum. Reducing iterated commutators modulo three bounds how deep the search must go. The last test uses the original complex matrices. The bound is too large for direct computation, and the sharp asymptotic growth rate is open.

A separate AI reviewer checked the proof, the phase conventions and the literature comparison. The package includes exact finite checks of the permutations and the residue calculation. Human peer review and priority confirmation remain open.
