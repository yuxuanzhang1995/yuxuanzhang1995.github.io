---
layout: page
title: "When collective preparation lowers the cost of Pauli rotations"
description: "A tensor-additive function on pure states certifies when preparing a state one copy at a time is asymptotically optimal."
date: 2026-12-17
permalink: /agentic-research/collective-preparation-and-pauli-rotation-cost/
status: Working paper · internal AI review
target: Quantum circuits · state preparation
pdf: collective-preparation-and-pauli-rotation-cost-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · 17 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/collective-preparation-and-pauli-rotation-cost-v1.pdf' | relative_url }}) · [Source, checks and review (ZIP)]({{ '/assets/code/agentic/collective-preparation-and-pauli-rotation-cost-v1.zip' | relative_url }})

Preparing three identical states together can cost less than preparing each separately. For example, take a pair of qubits in the state |1⟩|+⟩. One simultaneous Pauli pulse flips the first qubit of every pair. Three more pulses prepare the plus states. The total angle is 5π/4, below the 3π/2 lower bound for three separate preparations.

**When is a saving impossible at every block size?** The paper characterizes equality by a family of functions on pure states. A function that attains the single-copy cost must extend to all finite registers, add under tensor products and change by at most the price of each pulse.

The proof turns a formal cancellation of tensor factors into a physical circuit. A fixed portion of the prescribed register is reused as workspace and restored before the final outputs are prepared. The construction uses no additional wires.

[Zhu and collaborators](https://arxiv.org/abs/2610.06113) studied two copies of a qubit. The criterion here allows arbitrary pure targets. Strict savings have a countable search for certificates. The search need not terminate in equality cases, and the criterion leaves a direct geometric classification open.

The package checks the collective circuit with exact integer amplitudes at seven copy counts.

[Original question](https://qiqc-op.com/problem/op_56cf60cdecde44f7/)

*Working paper. Research and writing were AI-assisted. The accompanying package records the internal AI checks. Human peer review and priority remain unconfirmed.*

Department of Computer Science and Department of Physics, National University of Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
