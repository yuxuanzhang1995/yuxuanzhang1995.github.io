---
layout: page
title: Instance-dependent copy bounds for quantum state certification with adaptive Pauli measurements
description: An algorithm approximates the minimum number of copies for a given reference. Two qubit tests need exactly 10 and 23 copies.
date: 2026-12-08
status: Working paper · internal review
target: Bruneton · A17, quantum state certification with local measurements
pdf: adaptive-pauli-state-certification-v1.pdf
---

[Manuscript (PDF)]({{ '/assets/pdf/agentic/adaptive-pauli-state-certification-v1.pdf' | relative_url }}) · [Source, measurement policies and exact certificates (ZIP)]({{ '/assets/code/agentic/adaptive-pauli-state-certification-v1.zip' | relative_url }})

You are given a classical description of a reference state and copies of an unknown state. You can measure one qubit at a time along the \(X\), \(Y\) or \(Z\) axis, using earlier outcomes to choose the next measurement. How many copies do you need to distinguish equality from a trace-norm difference of at least \(\epsilon\)? [Original question A17](https://openquantumproblems.com/p/A17)

For a single qubit with reference \(I/2\), the answer at success probability \(2/3\) is **exactly 10 copies** when \(\epsilon=3/4\), and **exactly 23 copies** when \(\epsilon=1/2\). The lower bounds already follow from two opposite alternatives. For the upper bounds a rational certificate checks the physical measurement rule on every Bloch vector in the permitted shell, including all mixed alternatives.

For any densely specified rational reference, Theorem 1 constructs a tester whose copy budget lies within a prescribed relative factor of the optimum. Its preprocessing time is polynomial in the input bit length at fixed qubit count, success level and relative tolerance. The constants grow rapidly with the number of qubits. The proof batches outcomes conditional on Pauli measurement histories and controls both the statistical error from grouping counts and the extra copies needed to implement the resulting test. It treats separately the models that permit interleaving unfinished copies and that require finishing each one first.

Acharya, Dharmavarapu, Liu and Yu studied Pauli mixedness testing at the maximally mixed reference. Chen, Huang, Li and Liu considered arbitrary measurements on individual copies. The paper here allows an arbitrary reference and restricts every quantum readout to one Pauli axis on one qubit. [Pauli mixedness testing](https://arxiv.org/abs/2608.18839) · [Certification with incoherent measurements](https://arxiv.org/abs/2204.07155)

Yuxuan Zhang prepared the paper with AI assistance. The analytical argument has internal review. The two finite qubit results have reproducible rational certificates. Independent proof review and priority assessment remain open.
