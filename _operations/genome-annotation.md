---
title: Genome annotation
order: 9
summary: Predict genes and their coordinates in each assembled sequence.
inputs: [Genome assemblies, or extracted plasmid sequences]
outputs: [Annotated genes per sequence (GFF or GenBank)]
---
Annotation turns a sequence into a list of genes with positions and names. Comparisons that work from genes rather than nucleotide positions need it first: a core gene alignment is built from genes shared across samples, and a visual comparison of two sequences draws the genes it finds in each.

The same operation applies to whole genomes and to extracted plasmid sequences, so a protocol that compares both annotates each in turn.
