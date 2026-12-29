---
layout: page
title: Local-unitary equivalence of graph states and the cost of non-Clifford control
description: Given a set of qubits with non-Clifford control, we can test in polynomial time whether it suffices. Finding a smallest such set is NP-hard.
date: 2026-12-29
original_date: 2026-09-22
last_revised: 2026-12-29
status: proof candidate
pdf: graph-lu-polynomial.pdf
target: QIQCOP problem op_66affd4b198fd445
author: Yuxuan Zhang
archive_doi: 10.5281/zenodo.22969546
archive_pdf: https://zenodo.org/records/22969546/files/graph-lu-polynomial.pdf
---

**Yuxuan Zhang** · Extended manuscript · 29 December 2026

[Manuscript (PDF, 49 pages)]({{ '/assets/pdf/agentic/graph-lu-polynomial.pdf' | relative_url }}) · [LaTeX and checks (ZIP)]({{ '/assets/code/agentic/graph-lu-polynomial-source.zip' | relative_url }}) · [Computations only (ZIP)]({{ '/assets/code/agentic/graph-lu-computations.zip' | relative_url }})

Suppose a source has already sent one qubit to each of several laboratories. The experiment calls for a different graph state. Can the laboratories make the change just by rotating the qubits they hold?

In both examples below, the six open circles start with no edges between them. We want to add all fifteen edges. In the star, a quarter turn at the hub and a reverse quarter turn at each leaf do the job. All seven gates are Clifford gates.

<figure style="margin:1.5rem auto;max-width:50rem">
<a href="{{ '/assets/pdf/agentic/graph-lu-polynomial.pdf' | relative_url }}#page=2"><img src="{{ '/assets/img/agentic/graph-lu-conversions.png' | relative_url }}" width="1372" height="862" style="display:block;width:100%;height:auto;background:white" alt="A seven-qubit star becomes a complete graph using Clifford gates. Joining the six inner vertices of a 27-qubit graph requires non-Clifford rotations at every site."></a>
<figcaption style="margin-top:.6rem;font-size:.92em">Figure 1. The blue qubits rotate about X and the open circles about Z. Both conversions leave every qubit in its original laboratory.</figcaption>
</figure>

Try the same operation at each outer vertex in the lower graph and every new edge disappears. Each pair shares ten outer neighbours, so each edge flips ten times. [Tsimakuridze and Gühne](https://arxiv.org/abs/1611.06938) found the rotations shown in the figure. Could even one laboratory get by with Clifford gates alone? Lemma 6.2 shows that all 27 need non-Clifford control.

## Which laboratories need the extra control?

Now join three copies of the lower graph using 18 more qubits. This time the target differs by just **one edge**. The minimum is still 27, but any one of the three blocks will do. No single laboratory is indispensable.

The [99-qubit example (JSON)]({{ '/assets/code/agentic/graph-lu-example99.json' | relative_url }}) gives both graphs and four exact conversions. One uses non-Clifford gates at 81 sites. The other three use disjoint sets of 27 sites each.

For any prescribed set of laboratories, we can decide in polynomial time whether it suffices and, if so, construct the gates. Allow the experimenter to choose up to **K** laboratories and the decision problem becomes NP-complete. This holds even for connected graphs of maximum degree 19 that differ by one edge, with a working conversion supplied. The cost counts qubits whose local gate is non-Clifford.

The rotations also tell us how to verify a target. For the lower pair, rotating the measurement axes carries the two-setting test of the bipartite source over to the target, preserving its ideal spectral gap of one half.

## How the algorithm developed

The [original question](https://qiqc-op.com/problem/op_66affd4b198fd445/) allows arbitrary single-qubit unitaries and keeps the labels fixed. The algorithm of [Claudet and Perdrix](https://doi.org/10.4230/LIPIcs.ICALP.2025.59) tests constraints on subsets of vertices. The key observation is that rows for pairs and triples generate all the higher-order constraints by a simple linear operation. We can keep a small generating set throughout.

The [first arXiv version](https://arxiv.org/abs/2610.00527v1), submitted on 30 September 2026, gave the polynomial-time test, exact gate construction and a count of the local Clifford classes in an orbit. [Wang](https://arxiv.org/abs/2612.11944) subsequently accelerated unrestricted conversion, using the weighted closure and [generating the triples from compressed pair rows](https://arxiv.org/pdf/2612.11944#page=32). This website edition adds the results on prescribed sites and minimum cost.

## Checks and earlier versions

The computational checks cover 4,351 conversion decisions and 892 patterns of non-Clifford sites. For the 99-qubit example all four conversions were checked on every one of the 262,144 basis strings in the common support after a change of basis. The paper describes the internal checks and the role of AI in the research. The proofs remain open to independent review.

The work began in round 21. The [original working proof]({{ '/assets/code/agentic/graph-lu-polynomial-proof.txt' | relative_url }}), [September manuscript on Zenodo](https://zenodo.org/records/22969546/files/graph-lu-polynomial.pdf), [September source package](https://raw.githubusercontent.com/yuxuanzhang1995/yuxuanzhang1995.github.io/4ae957e67180e403b4f9bc8a5ad73a4d5da6b8af/assets/code/agentic/graph-lu-polynomial-source.zip) and [QIQC issue #97](https://github.com/Naixu-Guo/quantum-open-problems/issues/97) document that earlier version.
