---
layout: page
title: A 59-qubit permutation-invariant code correcting four arbitrary errors
description: The conjectured minimum is 61 qubits. An exact certificate gives a shorter code, and six length exclusions put the minimum between 52 and 59.
date: 2026-12-13
status: Working paper · independent AI review
target: Quantum error correction · symmetric codes
pdf: symmetric-code-59-qubits-v1.pdf
---

Yuxuan Zhang · 13 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/symmetric-code-59-qubits-v1.pdf' | relative_url }}) · [Source, certificates and review (ZIP)]({{ '/assets/code/agentic/symmetric-code-59-qubits-v1.zip' | relative_url }})

**59 qubits suffice to correct four arbitrary errors** while leaving both logical words invariant under every permutation. The proposed minimum 3<i>t</i><sup>2</sup> + 3<i>t</i> + 1 gives 61 at <i>t</i> = 4. This counterexample answers the [minimum-length question](https://qiqc-op.com/problem/op_2fba72464e1b4de4/) in the negative. The exact minimum at four errors remains between **52 and 59**. [Bond et al., Conjecture 3.1](https://arxiv.org/html/2603.10981v1)

The first word uses binary strings whose number of ones is divisible by three. Reflection, complex conjugation and alternating signs give the second word, supported on weights congruent to two modulo three. The key test is whether any eight qubits reveal logical information. All their matrix elements reduce to 36 independent real quadratic equations. A rational contraction estimate proves that these equations have a common zero in a specified box. The two words give different expectation values for a product of nine Pauli Z operators, so the distance is exactly nine.

The same code, represented in two optical modes with 59 photons, corrects **eight photon losses**. This refutes the minimum in Conjecture 5 of [Giannisis Manes, Subramanian and Jiang](https://arxiv.org/html/2610.00561v1). Their separate existence conjecture at the proposed lengths is compatible with this shorter code.

The [earlier working paper]({{ '/agentic-research/finite-certificates-symmetric-quantum-codes/' | relative_url }}) includes a 61-qubit construction. [Xiang’s report of 9 December](https://github.com/jpbruneton/open_quantum_problems/issues/108) also gives 61 qubits and reports a general bound that implies at least 50 here. Starting from [Zhang and Chen’s bound](https://arxiv.org/html/2612.00683v1), six rational certificates exclude every length from 46 through 51.

A separate AI reviewer reconstructed the equations from all 165 Pauli types through weight eight, certified the root with an exact inverse, and checked the six exclusions by a different calculation using partial traces. The supplement includes the verification programs. Human peer review and priority confirmation remain open.
