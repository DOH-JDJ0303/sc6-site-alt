---
title: Plasmid detection and typing
order: 14
summary: Identify which contigs in each genome belong to plasmids, and which typed plasmids each genome carries.
inputs: [Genome assemblies, Plasmid reference database]
outputs: [Extracted plasmid sequences per genome, Plasmid presence and absence calls]
---
A genome assembly arrives as contigs with no label saying which came from the chromosome and which from a plasmid. This operation separates them, so plasmid sequence can be compared between genomes on its own, and assigns each plasmid to a type or group that can be called present or absent in a genome.

The two products serve different purposes. The presence and absence calls support counting which isolates carry a plasmid of concern; the extracted sequences are what later steps align, measure, and draw to judge whether two genomes carry the same plasmid or merely the same type.
