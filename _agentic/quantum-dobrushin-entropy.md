---
layout: page
title: "Entropy decay for quantum block updates under a Dobrushin–Shlosman condition"
description: "When local updates remove a one-site difference faster than they spread it, the same dynamics erases a fixed fraction of the remaining relative entropy in constant time."
date: 2026-12-27
permalink: /agentic-research/quantum-dobrushin-entropy/
status: Working paper · internal AI review
target: Thermal states · Quantum Markov dynamics
pdf: quantum-dobrushin-entropy-v1.pdf
author: Yuxuan Zhang
---

Yuxuan Zhang · Version 1.0 · 27 December 2026

[Manuscript (PDF, 33 pages)]({{ '/assets/pdf/agentic/quantum-dobrushin-entropy-v1.pdf' | relative_url }}) · [Source, numerical checks and review notes (ZIP)]({{ '/assets/code/agentic/quantum-dobrushin-entropy-v1.zip' | relative_url }})

How much of a small error survives the next second of a thermalization process? A worst-case mixing time tells us when all initial states are close to equilibrium. It can say very little about a state that was already close at the start.

[Rouzé and Stilck França](https://arxiv.org/html/2610.03578v2) test the fate of a difference initially confined to one site. A block update may remove the difference or spread it to other sites. If removal wins by a fixed margin at every starting site, they obtain rapid mixing. They ask whether such a test also controls entropy.

## What decays

For finite-range spin systems with bounded local dimensions and bounded strength per site, **including the on-site fields**, the paper proves a size-independent rate of relative entropy decay under a uniform positive margin in the individual physical-site tests. In particular the finite-time block heat bath on planar regions keeps its original rates and update durations.

If the initial state is ρ and the Gibbs state is σ, the bound is

<div style="text-align:center;margin:1.1rem 0;font-size:1.08em;">D(ρ<sub>t</sub> ‖ σ) ≤ e<sup>−αt</sup> D(ρ ‖ σ) &nbsp; for every t ≥ 0.</div>

Here α is positive and independent of the number of spins. The theorem treats exponentially localized updates satisfying KMS detailed balance in any fixed lattice dimension. For the block heat bath, Section 12.3 also controls the mean relative entropy after a random update, even if we keep the record of which block was chosen.

## Why the choice of update matters

Set every Hamiltonian term to zero and give each pair of spins a clock. A reset erases a Pauli signal on either spin and a signal shared by both at the same rate. With independent clocks on the two spins, either clock can erase the shared signal. Matching the one-spin rate leaves a factor of two for the pair.

<figure style="margin:1.35rem 0;">
  <a href="{{ '/assets/img/agentic/quantum-dobrushin-entropy-v1.png' | relative_url }}" aria-label="Enlarge the pair reset example">
    <img src="{{ '/assets/img/agentic/quantum-dobrushin-entropy-v1.png' | relative_url }}" alt="A four by four grid with horizontal pair clocks. After one unit of rescaled time the pair clock retains about 37 percent of the two-spin signal. Independent site clocks retain about 14 percent." style="display:block;width:100%;height:auto;background:white;">
  </a>
  <figcaption style="font-size:.93em;line-height:1.5;margin-top:.6rem;">The solid curve gives single-spin decay for both clocks and two-spin decay for the pair update. The dashed curve gives two-spin decay for independent clocks. Time is in units of the single-spin decay time.</figcaption>
</figure>

[Open Mathematical Physics](https://github.com/xiaotai-yang/open-math-physics/blob/f53beeaa0bc2cb6f8de5160cd93309dc4129674f/mixing-times/planar-gibbs/planar-gibbs.tex#L121-L191) proves a stronger conclusion for its on-site CKG sampler on open qubit squares. A uniform spectral gap there suffices for entropy decay even with a passive quantum memory. Its [companion manuscript](https://github.com/xiaotai-yang/open-math-physics/blob/f53beeaa0bc2cb6f8de5160cd93309dc4129674f/equivalences/gibbs-two-tables-proofs.tex) also discusses bounded local dimensions.

The present proof uses their construction of a localized Gibbs purification and their comparison of entropies. The extra work connects the physical influence test to the dissipation of the specified block channels. A code allows the proof to test the updates beside an arbitrary reference. Two auxiliary evolutions isolate a region and its exterior. The resulting local tests can then be expressed through the operators of the original updates. The reference and the auxiliary clocks enter the proof only.

## Scope and review

This is an analytic proof for the state of the spin system. A rate uniform over arbitrary field strengths, a conclusion from a spectral gap alone for general blocks and a faster simulation algorithm remain outside its scope.

Yuxuan Zhang directed the research and designed the workflow. AI systems developed and checked the derivations, searched the literature, ran numerical checks and prepared the manuscript. An AI reviewer from the same model family examined the proof in a fresh context. The supplement records the checks and their limits. External peer review and priority remain unconfirmed.

Department of Computer Science and Department of Physics, National University of Singapore, Singapore · [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg)
