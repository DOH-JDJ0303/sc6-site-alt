---
title: Distance-based reference screening
operation: reference-selection
requires: [candidate-references, raw-reads]
produces: [reference-genome]
summary: Estimate the distance from each sample to a set of candidate genomes and pick the closest one that works for every sample.
use_when:
  - The lineage of the samples is unknown, or several candidate genomes look plausible.
  - Samples may span more than one lineage, so a reference has to be checked against all of them.
avoid_when:
  - when: A closed genome from the known lineage of your samples is already available.
    use: lineage-matched-reference-selection
implementations:
  - name: Mash
    url: https://github.com/marbl/Mash
  - name: ReferenceSeeker
    url: https://github.com/oschwengers/referenceseeker
---
Screening compares sketches of each sample's reads against candidate genomes and ranks them by estimated distance. Choose the candidate that is closest to the most distant sample rather than the one closest on average, because the alignment is limited by whichever sample maps worst.

If no single candidate gives acceptable mapping across all samples, the collection is probably too diverse for one reference. Reference-free SNP calling is the alternative, at the cost of genome coordinates and of recombination filtering.
