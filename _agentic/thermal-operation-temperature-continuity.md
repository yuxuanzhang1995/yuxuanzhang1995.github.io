---
layout: page
title: Temperature continuity of thermal operations
description: A bound determined by the system's energy range controls how much a change in bath temperature can change the available quantum channels.
date: 2026-11-29
status: Complete proof candidate · internal review
target: Frederik vom Ende · Conjecture 8 on thermal operations
pdf: thermal-operation-temperature-continuity-v1.pdf
author: Yuxuan Zhang
---

**Yuxuan Zhang<sup>1,2</sup>** · Version 1.0 · 29 November 2026

<sup>1</sup> École Polytechnique Fédérale de Lausanne  
<sup>2</sup> Princeton University

[Manuscript (PDF)]({{ '/assets/pdf/agentic/thermal-operation-temperature-continuity-v1.pdf' | relative_url }}) · [Source, proof review and numerical controls (ZIP)]({{ '/assets/code/agentic/thermal-operation-temperature-continuity-v1.zip' | relative_url }}) · [Original conjecture](https://arxiv.org/html/2207.11189#S3)

Changing the temperature of a fixed heat bath changes its Gibbs state smoothly. Thermal operations allow a different finite bath for every experiment. Its size and energy range can grow without limit. Frederik vom Ende asked whether the whole set of channels still varies continuously with temperature when the system is fixed.

Let Δ be the span of the system's energies, and let β and β′ be inverse temperatures. For every channel attainable in closure at β, there is a channel attainable in closure at β′ whose diamond distance from the first is at most **2(1 − exp(−Δ|β − β′|))**. This norm allows an observer to keep a quantum reference entangled with the input. The comparison also works in the opposite direction and includes an infinitely hot bath.

The construction makes extra copies of each bath energy level. How many copies to make depends on the energy, so their new thermal weights reproduce the old distribution. Energy conservation limits each bath transition to a change of at most Δ. A common fraction of the copies can therefore reproduce the old dynamics across every input energy, preserving coherences. A swap that resets the system to its Gibbs state shows why a linear dependence on a small inverse-temperature change is necessary.

The proof covers Conjecture 8 of the original paper. The supplement checks the common-copy argument, both temperature directions and the infinite-temperature endpoint. The result has undergone internal review. Independent specialist review and priority remain open.
