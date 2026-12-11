---
layout: page
title: Finite certificates and a strict asymptotic length bound for permutation-invariant quantum codes
description: Exact symmetric quantum codes through nine errors and a lower length coefficient strictly above two for arbitrary complex codes.
date: 2026-12-11
status: Working paper · independent AI review
target: Quantum error correction · symmetric codes
pdf: symmetric-code-length-bounds-v1-1.pdf
---

Yuxuan Zhang · 11 December 2026 · Version 1.1

[Manuscript (PDF)]({{ '/assets/pdf/agentic/symmetric-code-length-bounds-v1-1.pdf' | relative_url }}) · [Source, certificates and review (ZIP)]({{ '/assets/code/agentic/symmetric-code-length-bounds-v1-1.zip' | relative_url }})

How many physical qubits does it take to protect one logical qubit if permuting the physical qubits must leave every codeword unchanged? For three through nine arbitrary errors, we certify codes on **37, 61, 91, 127, 169, 217 and 271 qubits**, respectively. At the fixed lengths 37 and 61 this also determines the largest possible distances, 7 and 9.

Each certificate describes a small box around a list of rational coefficients. Exact arithmetic proves that the box contains a point where the erased qubits reveal no information about the logical qubit. At 127 qubits the test encloses a solution of 63 physical equations plus normalization. Changing one coefficient sign leaves the normalization intact but violates an erasure equation everywhere in the altered box.

For the general lower bound, write <i>n</i><sub>min</sub>(<i>t</i>) for the minimum length correcting <i>t</i> arbitrary errors. We prove

<p style="text-align:center">lim inf<sub><i>t</i> → ∞</sub> <i>n</i><sub>min</sub>(<i>t</i>)/<i>t</i><sup>2</sup> &gt; 2.</p>

This holds for arbitrary complex symmetric codes. The proof sharpens a differential inequality of Zhang and Chen. The coherent-state symbol of a rank-two projector cannot be almost constant on every disk of the natural angular scale. Such flatness would require three nonzero orthogonal vectors in a two-dimensional complex space. [Zhang and Chen](https://arxiv.org/html/2612.00683v1)

Bond and coauthors had numerical constructions through five errors. Giannisis Manes, Subramanian and Jiang supplied the fixed-length distance upper bounds used here. Aydin, Alekseyev and Barg had earlier certified a 19-qubit code. The conjectured formula <i>n</i><sub>min</sub>(<i>t</i>) = 3<i>t</i><sup>2</sup> + 3<i>t</i> + 1 is still open. In particular, the 127-qubit construction leaves open whether a shorter code corrects six errors. [Bond et al.](https://arxiv.org/abs/2603.10981) · [Giannisis Manes et al., Supplement VII](https://arxiv.org/html/2610.00561v1) · [Aydin et al.](https://arxiv.org/abs/2310.05358)

For the three largest cases we used binary tetrahedral symmetry to find candidate coefficients. Two exact tests then enclosed roots of the physical erasure equations without assuming that the roots retain the search symmetry. For seven, eight and nine errors, the explicit all-error construction of Aydin, Alekseyev and Barg gives lengths 211, 273 and 343, respectively. [Aydin et al., Theorem 5.3](https://arxiv.org/html/2310.05358)

A separate AI reviewer checked all seven physical certificates, independently reconstructed the published upper-bound witnesses at 37 and 61, and checked the rank-two proof. The source package includes the exact tests. Human peer review and priority confirmation remain open.
