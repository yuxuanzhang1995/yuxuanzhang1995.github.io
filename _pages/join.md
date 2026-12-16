---
layout: page
permalink: /join/
title: join us
description: What's open now, what's closed, and how to get in touch.
nav: true
nav_order: 4
---

<style>
table.jdates{width:100%;border-collapse:collapse;margin:.6rem 0 1rem}
table.jdates th,table.jdates td{text-align:left;padding:.45rem .6rem;border-bottom:1px solid var(--global-divider-color);font-size:.95rem}
table.jdates th{color:var(--global-text-color-light);font-weight:600}
.jstatus{margin:.8rem 0 2rem;border-top:1px solid var(--global-divider-color)}
.jrow{display:flex;justify-content:space-between;align-items:center;gap:1rem;padding:.65rem .1rem;border-bottom:1px solid var(--global-divider-color)}
.jwhat{font-weight:600}
.jnote{display:block;font-weight:400;font-size:.9rem;color:var(--global-text-color-light)}
.jpill{flex:none;font-size:.78rem;font-weight:600;padding:.15rem .65rem;border-radius:999px;white-space:nowrap}
.jopen{background:rgba(46,160,67,.14);color:#1a7f37}
.jclosed{background:rgba(128,128,128,.16);color:var(--global-text-color-light)}
.jsoon{background:rgba(210,153,34,.18);color:#9a6700}
html[data-theme="dark"] .jsoon{color:#e3b341}
html[data-theme="dark"] .jopen{color:#56d364}
article h2{margin-top:2.4rem}
article h3{font-size:1.2rem;font-weight:600;margin-top:1.6rem}
</style>

**This year's postdoc search is closed. PhD applications for August 2027 close on 15 December 2026.
Still open: the industrial PhD positions with BlueQubit, summer research internships, and visits
with your own funding.**

<div class="jstatus">
<div class="jrow"><div class="jwhat"><a href="#ipp">Industrial PhD with BlueQubit</a><span class="jnote">Up to three positions. Singapore Citizens and Permanent Residents only.</span></div><span class="jpill jopen">Open</span></div>
<div class="jrow"><div class="jwhat"><a href="#sri">Summer research internship</a><span class="jnote" data-after="Applications for summer 2027 have closed.">Ten weeks from May 2027, funded by the School of Computing. Apply by 15 January 2027.</span></div><span class="jpill jopen" data-closes="2027-01-15T23:59:59+08:00">Open</span></div>
<div class="jrow"><div class="jwhat"><a href="#visitors">Visiting students and researchers</a><span class="jnote">If you bring your own funding.</span></div><span class="jpill jopen">Open</span></div>
<div class="jrow"><div class="jwhat"><a href="#nus">Project students already at NUS</a><span class="jnote">Master's, FYP and UROP.</span></div><span class="jpill jopen">Open</span></div>
<div class="jrow"><div class="jwhat"><a href="#phd">PhD students</a><span class="jnote" data-after="Next intake is January 2028.">August 2027 intake, through Computer Science. The intake after that is January 2028.</span></div><span class="jpill jsoon" data-closes="2026-12-15T23:59:59+08:00">Closing soon: 15 Dec</span></div>
<div class="jrow"><div class="jwhat">Postdocs</div><span class="jpill jclosed">Closed for 2027</span></div>
</div>

<p style="font-size:.9rem;color:var(--global-text-color-light);margin-top:-1.2rem">As of December 2026.</p>

<script>
/* once a row's deadline (Singapore time) has passed, show it as closed */
(function(){
  document.querySelectorAll('.jpill[data-closes]').forEach(function(p){
    if (Date.now() <= Date.parse(p.getAttribute('data-closes'))) return;
    p.textContent='Closed for 2027'; p.className='jpill jclosed';
    var n=p.parentNode.querySelector('.jnote[data-after]');
    if (n) n.textContent=n.getAttribute('data-after');
  });
})();
</script>

## What's open

### Industrial PhD with BlueQubit {#ipp}

We have up to three PhD positions under EDB's
[Industrial Postgraduate Programme](https://www.comp.nus.edu.sg/programmes/pg/phdcs/industrial/),
joint with [BlueQubit](https://www.bluequbit.io/). You're enrolled in the NUS PhD programme and
employed by BlueQubit at the same time. The programme is open to Singapore Citizens and Permanent
Residents only. [Details and how to apply]({{ '/industrial-phd/' | relative_url }}).

### Summer research internship {#sri}

The School of Computing runs a
[Summer Research Internship](https://www.comp.nus.edu.sg/programmes/pg/events/res-internship/):
ten weeks at NUS starting in May 2027, with a scholarship of S$500 a week, S$5,000 in total. It's
open to students from all countries. You arrange your own accommodation.

The deadline is 15 January 2027. Interviews are held as applications come in, so apply early. If
you'd like to work with me, name me as your preferred advisor on the form and email me, so I know
to look for your application. The school does the matching, so it isn't guaranteed.

It's also a good way to try out the group before applying for a PhD.

### Visitors with their own funding {#visitors}

We have positions for visiting students and researchers. For long-term visits, we prefer that you
bring your own funding, for example a scholarship from your home country or a joint-PhD programme.
If you're applying for one, email me early and I'll write the invitation letter.

Visiting PhD students register at NUS as non-graduating research students. Unless your university
has an exchange agreement with NUS, that means paying a research fee each semester, so include it
in your funding application. The NUS application goes in at least 12 weeks before you start.

The same goes for postdocs who hold a fellowship or want to apply for one. These are the ones that
fit:

- [Schmidt AI in Science Postdoctoral Fellowship](https://www.nus.edu.sg/research/odprt-home/fellowships/eric-and-wendy-schmidt-ai-in-science-postdoctoral-fellowship):
  NUS is one of nine host universities. Up to two years.
- [NUS Fellows Programme (Southeast Asia)](https://nus.edu.sg/research/odprt-home/fellowships):
  six to twelve months, for researchers from ASEAN countries. We write the proposal together.
- [NRF Fellowship](https://www.nrf.gov.sg/grants/nrff/): for people within about seven years of
  their PhD who want to run their own programme.
- [CQT Alice Fellowship](https://www.cqt.sg/alice-prizes/): for women researchers in quantum
  science. A CQT group leader makes the nomination, so this one runs through a CQT colleague
  co-hosting with me.
- Fellowships from your home country that can be held abroad, such as MSCA, SNSF Postdoc.Mobility,
  DFG Walter Benjamin or JSPS. Get in touch early and we'll work on the proposal together.

### Students already at NUS {#nus}

Master's, FYP and UROP students at NUS: just email me.

## PhD students {#phd}

Applications for the August 2027 intake close on 15 December 2026, through Computer Science. The
Physics deadline for that intake has passed. The intake after that is January 2028.

Apply to the NUS PhD programme in Computer Science or in Physics. If you're admitted you're
funded: the NUS Research Scholarship covers tuition and a monthly stipend, and you ask for it on
the same application form. Strong applicants are also considered, from that same form, for
better-paid awards: the
[President's Graduate Fellowship](https://nusgs.nus.edu.sg/scholarships/presidents-graduate-fellowship)
and, in Physics, the
[Dean's Graduate Fellowship](https://nusgs.nus.edu.sg/scholarships/faculty-of-science-deans-graduate-fellowship).
The [AI Singapore PhD Fellowship](https://nusgs.nus.edu.sg/scholarships/ai-singapore-scholarship)
works by university nomination, so if your project is AI-heavy, tell me.

The two departments have different deadlines:

<table class="jdates">
<tr><th>Intake</th><th>Physics</th><th>Computer Science</th><th>A*STAR (AGS, ACIS)</th></tr>
<tr><td>August 2027</td><td>15 November 2026 (passed)</td><td>15 December 2026</td><td>8 February 2027</td></tr>
<tr><td>January 2028</td><td>15 May 2027</td><td>15 June 2027</td><td>1 August 2027</td></tr>
</table>

Scholarships are given out as good applications come in, so apply early rather than on the deadline.

A\*STAR also funds PhDs at NUS, for international students as well as Singaporeans. The
[A\*STAR Graduate Scholarship](https://nusgs.nus.edu.sg/scholarships/astar-graduate-scholarship)
and, for computer science, the
[A\*STAR Computing and Information Science Scholarship](https://nusgs.nus.edu.sg/scholarships/astar-computing-and-information-science-acis-scholarship)
are separate applications with their own deadlines, shown in the last column above. The
[National Quantum Scholarships Scheme](https://www.cqt.sg/students/national-quantum-scholarships-scheme/)
funds quantum PhDs too. It needs a CQT supervisor, and I'm happy to co-supervise with a CQT
colleague.

If you can't find me in the supervisor list on the form, name me in your research statement
and email me, so I know to look for your application.

## What's closed

This year's postdoc search is closed.

## The group

The group started at NUS in December 2026. I hold a joint appointment in the
[School of Computing](https://www.comp.nus.edu.sg/cs/) and the
[Department of Physics](https://www.physics.nus.edu.sg/). We work on quantum advantage and where
classical simulation runs out, on simulating many-body and open quantum systems, and on machine
learning for quantum computers. The [research]({{ '/research/' | relative_url }}) page has the
details. There's room for theory, numerics and hardware-facing projects, for working with industry
partners including Quantinuum, Google and IBM, and for collaborating with groups across North
America, Europe and Asia.

You don't need a quantum background. Physics, computer science and applied maths are all good
starting points, and a lot of what I care about comes down to algorithms, optimisation or
statistics. If you're not sure you fit, write anyway.

## Singapore

Singapore is investing heavily in quantum and AI, and a lot of it is close by. The
[Centre for Quantum Technologies](https://www.cqt.sg/) is on the NUS campus, and the National Quantum
Processor Initiative is building trapped-ion and neutral-atom machines here. Quantum companies
building R&D in Singapore include Horizon Quantum, Quantinuum and Universal Quantum, and Google
DeepMind, NVIDIA and OpenAI have all set up AI research labs in the city.

## Getting in touch

Email me at [quantum.zhang@nus.edu.sg](mailto:quantum.zhang@nus.edu.sg) with your CV and a paragraph
on what you'd like to work on. A specific reaction to one of our papers tells me much more than
general interest. If you're applying for a PhD, say when and which scholarship. I read everything,
though replies can be slow.
