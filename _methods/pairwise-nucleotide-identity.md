---
title: Pairwise nucleotide identity and coverage
operation: pairwise-distance-calculation
requires:
  - [plasmid-sequences, genome-assemblies, consensus-genomes]   # any one: sequences, not an alignment
produces: [identity-matrix]
summary: Align every pair of sequences directly and report both their nucleotide identity and how much sequence they share.
use_when:
  - The sequences cannot be aligned end to end as a set, as is usual for plasmids that differ by insertions, deletions, and rearrangement.
  - Shared sequence matters as much as identity, for example two plasmids that match closely over half their length.
  - You need a similarity measure between assemblies without first building a multiple alignment.
avoid_when:
  - when: Sequences align end to end and you need SNP counts comparable with a published threshold.
    use: snp-distance-matrix
implementations:
  - name: MUMmer (nucmer and dnadiff)
    url: https://mummer4.github.io/
  - name: skani
    url: https://github.com/bluenote-1577/skani
---
Each pair of sequences is aligned on its own, and two numbers are reported: the identity within the aligned portion, and the proportion of each sequence that aligned at all.

Both numbers are needed, because either alone misleads. Two plasmids can be 99.9 per cent identical across the 40 per cent of their length that aligns while differing entirely elsewhere, which is a common pattern when one has acquired a transposon or lost a region. Reporting identity without coverage would present those as nearly the same plasmid.

This measure is the practical basis for grouping plasmids and for the links drawn in a similarity network: a pair is connected when it passes both an identity and a coverage threshold. State both thresholds with the results, since the groups they produce depend entirely on where they are set.

The same calculation, run against type-strain genomes rather than between your
own samples, is how assembly-based species identification works. If both are
needed, run them separately and keep them apart in reporting: one measures
similarity within the collection, the other places a sample against a reference
set.

> **Placeholder.** Identity and coverage thresholds for calling plasmids closely related are still to be defined locally, and vary by plasmid family.
