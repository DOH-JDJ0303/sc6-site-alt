---
title: SNP distance matrix
operation: pairwise-distance-calculation
requires:
  - [full-alignment, snp-alignment]   # any one; recombination filtering hands on the same type
produces: [snp-distances]
summary: Count pairwise SNP differences across every pair of samples in the alignment.
use_when:
  - You need a number for how different two samples are, for a cluster definition or a report.
  - You are comparing results against a published or locally established SNP threshold.
avoid_when:
  - when: The sequences cannot be aligned end to end, or gain and loss of sequence matters as much as substitutions, as between plasmids.
    use: pairwise-nucleotide-identity
implementations:
  - name: snp-dists
    url: https://github.com/tseemann/snp-dists
  - name: pairsnp
    url: https://github.com/gtonkinhill/pairsnp
---
The matrix counts differing positions for each pair of samples in the alignment it is given, so the alignment decides what the numbers mean. Distances from a recombination-filtered alignment are smaller than those from an unfiltered one, and distances from a core alignment depend on how much of the genome survived into the core.

Report alongside each matrix which alignment it came from, how large the compared core was, and how missing positions were handled. Distances from two different pipelines, or from the same pipeline with a different reference, are not interchangeable.
