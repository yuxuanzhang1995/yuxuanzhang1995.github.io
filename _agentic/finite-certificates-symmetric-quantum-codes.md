---
layout: page
title: Finite certificates and a strict asymptotic length bound for permutation-invariant quantum codes
description: Exact symmetric quantum codes through nine errors and a lower length coefficient strictly above two for arbitrary complex codes.
date: 2026-12-11
status: Working paper · independent AI review
target: Quantum error correction · symmetric codes
pdf: symmetric-code-length-bounds-v1-2.pdf
---

Yuxuan Zhang · 11 December 2026 · Version 1.2

[Manuscript (PDF)]({{ '/assets/pdf/agentic/symmetric-code-length-bounds-v1-2.pdf' | relative_url }}) · [Source, certificates and review (ZIP)]({{ '/assets/code/agentic/symmetric-code-length-bounds-v1-2.zip' | relative_url }})

**Update, 13 December 2026.** A [59-qubit code for four errors]({{ '/agentic-research/a-59-qubit-code-for-four-errors/' | relative_url }}) refutes the proposed minimum of 61. The constructions in this paper are unchanged.

How many physical qubits protect one logical qubit if permuting the physical qubits leaves every codeword unchanged? For one through nine arbitrary errors, we give exact codes on **7, 19, 37, 61, 91, 127, 169, 217 and 271 qubits**, respectively. Each displayed code has distance exactly twice its error count plus one. At fixed lengths 37 and 61 we also determine the largest possible distances among all symmetric codes, 7 and 9.

Each certificate encloses a code in a small box of coefficients and proves that erasing any specified set of up to twice the allowed error count reveals no logical information. At 127 qubits this requires 63 physical equations and normalization. Reversing a single coefficient sign preserves normalization but violates an erasure equation throughout the modified box. An explicit Pauli measurement on one more qubit than the erasure allowance distinguishes the two logical words.

All nine codes implement the defining logical action of the binary tetrahedral group by applying the same single-qubit rotation at each physical site. A rotation maps an enclosed solution back inside its uniqueness box. This verifies the odd-distance cases 3 through 19 of Conjecture 4 of Giannisis Manes, Subramanian and Jiang. Kubischta and Teixeira already gave an exact seven-qubit code with the larger binary icosahedral symmetry, and Aydin, Alekseyev and Barg had certified a 19-qubit code. [Giannisis Manes et al., Conjecture 4](https://arxiv.org/html/2610.00561v1) · [Kubischta and Teixeira](https://arxiv.org/abs/2305.07023) · [Aydin et al.](https://arxiv.org/abs/2310.05358)

For the general lower bound, write <i>n</i><sub>min</sub>(<i>t</i>) for the minimum length correcting <i>t</i> arbitrary errors. We prove

<p style="text-align:center">lim inf<sub><i>t</i> → ∞</sub> <i>n</i><sub>min</sub>(<i>t</i>)/<i>t</i><sup>2</sup> &gt; 2.</p>

This bound holds for arbitrary complex symmetric codes. The proof sharpens an inequality of Zhang and Chen. The coherent-state symbol of a rank-two projector cannot be almost constant on every disk of the natural angular scale. Such flatness would require three nonzero orthogonal vectors in a two-dimensional complex space. [Zhang and Chen](https://arxiv.org/html/2612.00683v1)

Bond and coauthors reported numerical codes through five errors. For seven, eight and nine errors, the explicit construction of Aydin, Alekseyev and Barg gives lengths 211, 273 and 343, respectively. This paper left open whether the minimum equals 3<i>t</i><sup>2</sup> + 3<i>t</i> + 1 for every <i>t</i>. In particular, a shorter code may correct six errors. [Bond et al.](https://arxiv.org/abs/2603.10981) · [Aydin et al., Theorem 5.3](https://arxiv.org/html/2310.05358)

A separate AI reviewer checked the nine enclosures, reconstructed the rotation on homogeneous polynomials, verified all nine distances, reconstructed the published distance upper certificates at lengths 37 and 61, and independently derived the strict asymptotic gap. The supplement includes the reports and exact arithmetic. Human peer review and priority confirmation remain open.
