---
title: Subtype-matched reference selection
operation: reference-selection
requires: [candidate-references]
produces: [reference-genome]
summary: Select a closed, well-annotated genome from the same subtype as the samples under analysis.
use_when:
  - A closed genome from the same species and subtype as the samples is available.
  - Results are to remain comparable with earlier analyses of the same subtype, which requires reusing the same reference.
  - A later step requires reliable genome coordinates, such as site masking or recombination filtering.
avoid_when:
  - when: The subtype of the samples is unknown, or no closed genome exists for it.
    use: distance-based-reference-screening
implementations:
  - name: NCBI RefSeq complete genomes
    url: https://www.ncbi.nlm.nih.gov/refseq/
---
The reference determines which parts of each sample can be compared: reads from regions absent in the reference do not map, and positions missing in any sample are dropped from the core alignment. A closed genome from the same subtype limits that loss and keeps coordinates stable.

Prefer a complete genome to a draft assembly, and reuse the same reference across analyses of the same subtype so that SNP distances remain comparable over time. Record the accession and version with the results.
