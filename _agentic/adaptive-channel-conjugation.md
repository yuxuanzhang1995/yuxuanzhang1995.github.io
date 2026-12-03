---
layout: page
title: Adaptive advantage and exact costs for quantum channel conjugation
description: Three adaptive calls beat parallel access for every input dimension of at least two when the output is a qutrit.
date: 2026-12-03
status: Working draft · internal review
target: QIQC · Multi-slot overhead of virtual channel conjugation
pdf: adaptive-channel-conjugation-v1.pdf
---

[Manuscript (PDF, 9 pages)]({{ '/assets/pdf/agentic/adaptive-channel-conjugation-v1.pdf' | relative_url }}) · [LaTeX source, rational certificates and verification code (ZIP)]({{ '/assets/code/agentic/adaptive-channel-conjugation-v1.zip' | relative_url }})

A circuit has three calls to the same unknown quantum channel. It can send all three inputs at once, or use the output of one call to choose the next input. How much does that choice help when the goal is to simulate the channel's complex conjugate? The simulation uses a signed mixture of physical circuits. Its cost is the sum of the absolute coefficients.

For a three-dimensional output, adaptive access has strictly lower optimal cost at **every input dimension of at least two**. With a qubit input the adaptive cost is between 3.22143133 and 3.22143135. The parallel cost exceeds 3.33054651. Rational certificates give the separation at small input dimensions. A symmetry of the permutation representation extends it to arbitrarily large inputs.

The manuscript also specifies the optimal cost for every finite choice of input dimension, output dimension and query count as a selected real root of an explicit polynomial. This gives an exact algorithm. Its direct determinant already has order \(5^{376}\) for three queries to a qubit-to-qutrit channel. The reported numerical intervals use much smaller rational certificates.

The earlier note gives the exact state-preparation formula, equality of adaptive and parallel costs for two queries, and qubit-channel examples of adaptive advantage. [Earlier note]({{ '/agentic-research/multi-slot-conjugation/' | relative_url }}) · [Original QIQC problem](https://qiqc-op.com/problem/op_06e9f0c7b3b62f3b/)

The paper and software have undergone internal review. Independent proof review and priority assessment remain open. The accompanying archive includes an offline check of all 6,545 channel monomials in the qubit-to-qutrit witness.
