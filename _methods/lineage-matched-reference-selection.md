---
title: Lineage-matched reference selection
operation: reference-selection
requires: [candidate-references]
produces: [reference-genome]
summary: Choose a closed, well-annotated genome from the same lineage as the samples under investigation.
use_when:
  - A closed genome from the same species and lineage as your samples is available.
  - You want results that are comparable with earlier analyses of the same lineage, which means reusing the same reference.
  - A later step needs reliable genome coordinates, such as site masking or recombination filtering.
avoid_when:
  - when: You do not know which lineage the samples belong to, or no closed genome for that lineage exists.
    use: distance-based-reference-screening
implementations:
  - name: NCBI RefSeq complete genomes
    url: https://www.ncbi.nlm.nih.gov/refseq/
---
The reference determines which parts of each sample can be compared at all: reads from regions absent in the reference do not map, and positions missing in any sample are dropped from the core alignment. A closed genome from the same lineage keeps that loss small and keeps coordinates stable.

Prefer a complete genome over a draft assembly, and reuse the same reference across analyses of the same lineage so that SNP distances stay comparable over time. Record the accession and version with the results.
