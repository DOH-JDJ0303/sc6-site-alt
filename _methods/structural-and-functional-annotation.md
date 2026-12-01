---
title: Structural and functional annotation
operation: genome-annotation
requires:
  - [genome-assemblies, plasmid-sequences]   # any one: whole genomes or extracted plasmids
produces: [annotations]
summary: Predict genes in each assembled sequence and assign them names and functions from curated databases.
use_when:
  - A later step compares genes rather than nucleotide positions, such as a core gene alignment or a gene-level visual comparison.
  - You need gene content differences between sequences, for example which genes two related plasmids do not share.
implementations:
  - name: Bakta
    url: https://github.com/oschwengers/bakta
  - name: Prokka
    url: https://github.com/tseemann/prokka
---
Coding sequences and other features are predicted from the assembly, then matched against curated databases to assign gene names and products. The output is one annotation file per sequence, in GFF or GenBank format, carrying the coordinates later steps work from.

Annotate every sequence in a comparison with the same tool, version, and databases. Gene names are how a pangenome tool decides that two sequences carry the same gene, so annotations made with different versions can split one gene family into two or merge two into one, which shows up as spurious gene content differences between samples.

Annotation quality follows assembly quality. Genes interrupted by contig boundaries are predicted as fragments, which a gene presence and absence matrix records as absence.
