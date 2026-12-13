---
layout: page
title: Doubly exponential bond dimension in exact mixtures of thermal spin chains
description: An interacting qubit chain forces doubly exponential bond dimension in the inverse temperature, matching the known exact upper bound.
date: 2026-12-13
status: Working paper · independent AI review
target: Thermal states · matrix product states
pdf: thermal-mps-interacting-chains-v1.pdf
---

Yuxuan Zhang · 13 December 2026 · Version 1.0

[Manuscript (PDF)]({{ '/assets/pdf/agentic/thermal-mps-interacting-chains-v1.pdf' | relative_url }}) · [Source, witnesses and review (ZIP)]({{ '/assets/code/agentic/thermal-mps-interacting-chains-v1.zip' | relative_url }})

How much entanglement must the pure states in a mixture carry to reproduce a one-dimensional Gibbs state **exactly**? For open qubit chains with nearest-neighbor terms of norm at most one, the worst-case optimal matrix product state bond dimension grows as

<p style="text-align:center">exp(exp(Θ(<i>β</i>))),</p>

where <i>β</i> is inverse temperature. [Bakshi, Choi and Pilatowsky-Cameo, Theorem 2.1](https://arxiv.org/html/2602.13386v2) give the upper bound with one ensemble valid across every cut. This paper proves the matching lower bound in temperature dependence. It excludes exp(<i>Cβ</i><sup><i>c</i></sup>) for every fixed pair of positive constants <i>C</i> and <i>c</i>.

The construction attaches a clock made of qubits to the right end of a data chain. A single measurement on the clock implements a polynomial filter in the difference between the energy of the whole system and the energy of the data. The desired outcome can be extremely rare. Comparing the weights of all competing energies to its weight shows that the conditional data state has maximal Schmidt number across the middle of the data.

The measurement acts entirely to the right of that cut. It cannot increase Schmidt rank in any pure component. Every exact ensemble of the original Gibbs state must therefore contain a component of maximal rank there. The proof includes every data particle sector and accounts for the rest of the clock Hilbert space. A variant uses rational couplings requiring only logarithmically many bits in the chain length.

The example uses inhomogeneous interactions. The [earlier free-fermion result]({{ '/agentic-research/sharp-thermal-mps-free-fermion-chains/' | relative_url }}) gave single exponential growth for a narrower class. The witness here leaves open the cost at fixed approximation error and the sharp [circuit-depth dependence](https://arxiv.org/abs/2609.35973).

A separate AI reviewer checked the analytic estimates, derived the endpoint comparison by a different argument and independently certified Schmidt numbers four and eight on 12 and 24 spins. The finite cases illustrate the construction. The proof of the asymptotic rate is analytic. Human peer review and priority confirmation remain open.
