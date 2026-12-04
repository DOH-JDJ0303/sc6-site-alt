---
title: Distance-based reference screening
operation: reference-selection
requires:
  - candidate-references
  - [genome-assemblies, raw-reads]   # assemblies preferred; reads where no assembly exists
produces: [reference-genome]
summary: Estimate the distance from each sample to a set of candidate genomes and select the closest one that is adequate for every sample.
use_when:
  - The subtype of the samples is unknown, or several candidate genomes are plausible.
  - Samples may span more than one subtype, so a reference must be checked against all of them.
avoid_when:
  - when: A closed genome from the known subtype of the samples is available.
    use: subtype-matched-reference-selection
implementations:
  - name: Mash
    url: https://github.com/marbl/Mash
  - name: ReferenceSeeker
    url: https://github.com/oschwengers/referenceseeker
---
Screening compares a sketch of each sample against the candidate genomes and ranks them by estimated distance. Use assemblies where available: sketches of reads carry sequencing error and reflect uneven depth, both of which bias the distance estimate, so screening from reads is an approximation applied where no assembly exists. Select the candidate closest to the most distant sample rather than the one closest on average, as the alignment is limited by whichever sample maps worst.

If no single candidate gives acceptable mapping across all samples, the collection is probably too diverse for one reference. Reference-free SNP calling is the alternative, at the cost of genome coordinates and of recombination filtering.
