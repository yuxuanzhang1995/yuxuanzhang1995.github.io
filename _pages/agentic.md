---
layout: page
permalink: /agentic-research/
title: agentic research
description: A dated log of research on open problems, led by the author with AI assistance.
nav: true
nav_order: 3
---

<style>
.arbox{border-left:3px solid var(--global-theme-color);background:rgba(128,128,128,.05);
  padding:.7rem 1rem;border-radius:3px;margin:1.6rem 0}
.arlog{list-style:none;padding:0;margin:1.2rem 0 0}
.arlog>li{padding:1.1rem 0;border-bottom:1px solid var(--global-divider-color)}
.arlog>li:last-child{border-bottom:0}
.arhead{display:flex;flex-wrap:wrap;align-items:baseline;gap:.6rem;margin-bottom:.15rem}
.ardate{color:var(--global-text-color-light);font-size:.85rem;letter-spacing:.03em;
  white-space:nowrap;font-variant-numeric:tabular-nums}
.arpill{font-size:.74rem;letter-spacing:.04em;text-transform:uppercase;padding:.1rem .45rem;
  border-radius:3px;border:1px solid var(--global-divider-color);color:var(--global-text-color-light);
  white-space:nowrap}
.arpill-hit{border-color:var(--global-theme-color);color:var(--global-theme-color)}
.artitle{font-weight:600;display:block;margin:.1rem 0}
.arsrc{color:var(--global-text-color-light);font-size:.9rem;display:block;margin-bottom:.45rem}
.arnote{color:var(--global-text-color-light);font-size:.9rem}
</style>

Over the last year I have watched AI systems go from fumbling textbook exercises to closing real
gaps in research mathematics. The question I keep coming back to is how much of that carries into
the problems I actually work on — quantum information, complexity, quantum many-body physics. The
only honest way to find out is to run the experiment.

The manuscripts stay here as a public research log. Selected manuscripts are also archived on Zenodo so that a
reader can retrieve and cite the exact version behind a claim. The archive provides a stable
research record; external proof review and literature novelty remain separate questions.

**Human and AI contributions.** The author set the research directions, designed the harness
that coordinated model tasks, tools, memory, and checking, supplied physical and mathematical
intuitions and proof skeletons, and guided the development and revision of the research ideas.
AI models developed detailed candidate arguments and derivations, searched the literature,
wrote and ran computational checks, and drafted and revised the manuscripts under this
supervision.

Most attempts do not close the problem. From 24 September 2026, new research entries are
published only when they cover the complete original question and pass the project's internal
verification. Partial results and exploratory bounds stay in the local research log. Earlier
entries retain their stated scope. Each public note records what was established and which
checks, source questions, or external reviews remain outstanding.

<div class="arbox">
<strong>What “verified” means here.</strong> Each entry states its checks. Some have exact
rational-arithmetic certificates; analytic proof candidates state whether their audit was
sequential or independent, and describe the checks performed. Neither label means external refereeing or formal proof-assistant
verification. Read each entry as a claim with its working attached. A proof candidate remains
open to correction, and literature novelty is a separate question.
The label “solved (negative)” records this research log's conclusion that an explicit
counterexample refutes the stated claim. It does not mean QIQCOP has accepted the result,
that an external expert has approved it, or that publication priority has been established.
</div>

The twenty-one archived manuscripts are collected in [*Agentic Proofs for QIQC: Collected Manuscripts*, version 1.3](https://doi.org/10.5281/zenodo.23417491) (16 October 2026). The [archive index](https://zenodo.org/records/23417491/files/README.md) identifies each paper and its date; the website articles link to the corresponding QIQC reports. Version 1.3 adds the two-pass Chernoff counterexample, which refutes the universal measured-exponent equality while leaving the optimal unrestricted LOCC and SEP exponents unresolved. The twenty earlier manuscript PDFs and their source archive are unchanged. Each archived paper’s entry below links to its Zenodo record.

The [22 October 2026 release]({{ '/agentic-research/2026-10-22/' | relative_url }}) adds ten internally reviewed manuscripts on Gibbs preparation and mixing, shallow-circuit sampling, Gaussian entanglement, cooling, reflected entropy and an accepted-instance attack bound. Each has a full PDF and a source package with proof and checking records. These ten website papers are separate from the twenty-one archived manuscripts above.

The [26 October 2026 release]({{ '/agentic-research/2026-10-26/' | relative_url }}) adds M26 on large-order QAOA energy bounds and G02 on near-critical weak-field Ising Gibbs preparation. Both have complete candidate manuscripts, PDFs and source packages. Their current audit is sequential; independent review of the complete manuscripts and their novelty remains outstanding.

The [Chernoff manuscript]({{ '/agentic-research/chernoff-two-pass/' | relative_url }}) was expanded to **version 2.0 on 29 October 2026**, by Yuxuan Zhang and Mao-Sheng Li. It adds a faithful qubit separation with an unbounded additive gap, existence of the optimal LOCC exponent, and explicit flagged-state rates. This is a website-only update; the Zenodo collection above retains manuscript v1.0.

The [expanded graph-state paper]({{ '/agentic-research/graph-lu-polynomial/' | relative_url }}) of **29 December 2026** asks which qubits need non-Clifford control. It includes a 99-qubit example with three disjoint optimal choices. The September manuscript remains in the Zenodo collection.

<div class="arbox">
<p style="margin:0 0 .55rem"><strong>If one of these problems is yours</strong> — and you have looked
at what our agents did with it and think it holds up — I would warmly invite you to join the paper as
a coauthor. Whoever sets the problem has done half the work, and I would rather write these up with
the people who posed them than about them. Write to me.</p>
<p style="margin:0">And if you think one of these is wrong, I would like to know — that is rather the
point of putting them somewhere public instead of on arXiv.
<a href="mailto:quantum.zhang@nus.edu.sg">quantum.zhang@nus.edu.sg</a></p>
</div>

## Log

<ul class="arlog">
{%- assign notes = site.agentic | sort: "date" | reverse -%}
{%- for item in notes -%}
  <li>
    <div class="arhead">
      <span class="ardate">{{ item.date | date: "%-d %B %Y" }}</span>
      <span class="arpill{% if item.status == 'solved (negative)' %} arpill-hit{% endif %}">{{ item.status }}</span>
    </div>
    <a class="artitle" href="{{ item.url | relative_url }}">{{ item.title }}</a>
    <span class="arsrc">{{ item.target }}</span>
    <span class="arnote">{{ item.description }}</span>
    {%- if item.pdf %}
    <span class="arnote"> &middot; <a href="{{ item.pdf | prepend: '/assets/pdf/agentic/' | relative_url }}">PDF</a></span>
    {%- endif %}
    {%- if item.archive_doi %}
    <span class="arnote"> &middot; <a href="https://doi.org/{{ item.archive_doi }}">Zenodo archive</a></span>
    {%- endif %}
  </li>
{%- endfor -%}
</ul>
