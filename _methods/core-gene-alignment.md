---
title: Core gene alignment
operation: genome-alignment
requires: [annotations]
produces: [full-alignment, gene-presence-absence]
summary: Build a pangenome from annotated genomes, then align the genes shared by all of them.
use_when:
  - The genomes are too diverse for a single reference to map well, or no suitable reference exists.
  - You want gene presence and absence alongside the alignment, for example to compare the gene content of related plasmids.
  - The comparison spans more than one lineage, where a reference-based core would shrink to a small fraction of the genome.
avoid_when:
  - when: Samples are closely related and you need maximum SNP resolution with genome coordinates for recombination filtering.
    use: reference-based-snp-calling
  - when: The sequences are small enough to align end to end and indels matter.
    use: multiple-sequence-alignment
implementations:
  - name: Panaroo
    url: https://github.com/gtonkinhill/panaroo
  - name: Roary
    url: https://sanger-pathogens.github.io/Roary/
---
Annotated genes are clustered across samples into orthologous groups. Groups present in nearly every sample form the core, and their alignments are concatenated into a whole-genome alignment; the remaining groups form the accessory genome, reported as a gene presence and absence matrix.

The two outputs answer different questions, and for plasmids both matter. The alignment measures nucleotide differences between the genes the sequences share, while the matrix shows which genes one carries and another does not, which is how plasmids most often differ.

Two parameters decide what the result means: the identity threshold for calling genes orthologous, and the proportion of samples a gene must be in to count as core. Record both, along with the core alignment length, since distances calculated from the alignment are only comparable between analyses that used the same settings. Annotation artifacts propagate here, so treat a gene that is absent in a single sample as a hypothesis to check in the assembly rather than a finding.
