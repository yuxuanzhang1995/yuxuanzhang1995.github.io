---
layout: page
title: "Hiding the Past of a Quantum Circuit"
description: "At fixed width, local edits at randomly chosen positions can hide which Clifford gate list was supplied. The optimal worst-case cost grows quadratically with the input length."
date: 2026-12-27
permalink: /agentic-research/hiding-the-past-of-a-quantum-circuit/
status: Preprint · AI-reviewed
target: Quantum information · Clifford circuits
pdf: hiding-the-past-of-a-quantum-circuit-v1.pdf
---

*Optimal Local Rewriting for Global Obfuscation of Clifford Circuit Histories*  
Anonymous preprint · Version 1.0 · 27 December 2026

[Read the paper (PDF)]({{ '/assets/pdf/agentic/hiding-the-past-of-a-quantum-circuit-v1.pdf' | relative_url }}) · [Download the LaTeX source and exact checker (ZIP)]({{ '/assets/code/agentic/hiding-the-past-of-a-quantum-circuit-v1.zip' | relative_url }})

One five-qubit circuit computes parity, applies a phase and uncomputes parity. A second applies single-qubit phases and a controlled phase on every pair. They act identically on every input. Their gate lists are easy to tell apart, even when both occupy the same number of slots. How long can that distinction survive if each edit sees only a few gates?

<figure style="margin:1.4rem 0;">
  <a href="{{ '/assets/img/agentic/hiding-the-past-of-a-quantum-circuit-v1.png' | relative_url }}">
    <img src="{{ '/assets/img/agentic/hiding-the-past-of-a-quantum-circuit-v1.png' | relative_url }}" alt="Two equivalent five-qubit circuits. One sampled position moves a CNOT into a neighboring blank. A separate two-wire insertion shows how different incoming gates give the same stored word. The last panel shows the common five-wire output." style="display:block;width:100%;height:auto;background:#fff;">
  </a>
  <figcaption style="margin-top:.55rem;">Figure 1. The two inputs have 9 and 35 native gates. At the preset time, each gives the complete tape shown in the last panel with probability at least 3/4. The figure abbreviates controlled phases and runs of blanks.</figcaption>
</figure>

Each attempt picks an address independently. At that address the protocol may read and rewrite at most 24 consecutive slots involving at most four wires. All workspace starts as identity gates. A marker in the list guides each arriving gate into the unique spelling of the suffix processed so far. The same slots serve the next gate. The observer sees every slot at the deadline, including the workspace and control marks. The sequence of attempts stays private.

For every fixed width of at least five qubits, the optimal worst-case number of attempts grows as <i>m</i><sup>2</sup>, where <i>m</i> is the public input capacity in gates. By then, the output distributions of any two equivalent inputs are within 1/4 in total variation distance. This counts draws that change nothing. At equal prior odds, even a reader who sees the entire final gate list can then guess its origin with probability at most 5/8. The upper bound is polynomial when the width varies as well. The updates are directed. The corresponding polynomial-time question for symmetric proposals remains open.

Perfect obfuscation of Clifford circuits by canonicalization was already known. This paper asks what it costs to reach a common description when the control itself must operate locally. [Broadbent and Kazmi, Section 4.1](https://arxiv.org/pdf/2005.14699#page=17)

A fresh Claude model session reviewed the mathematical draft, identified a two-qubit field-count correction and rechecked the PDF and source published here after the correction. The supplied checker covers the elementary gate identities. The insertion, controller and time bounds are proved in the paper. Figure 1 was drawn with Claude.
