---
title: MLST typing
operation: genome-typing
requires:
  - [genome-assemblies, clean-reads]   # any one: from assemblies, or directly from reads
produces: [typing-calls]
summary: Assign a sequence type from the alleles of a small set of housekeeping genes in a published scheme.
use_when:
  - You need the type label that other laboratories and the literature use for the species.
  - A quick first grouping of isolates is wanted before any alignment or tree is built.
  - Results have to be comparable with historical records, which are often held as sequence types.
avoid_when:
  - when: You need to tell apart isolates that share a sequence type, as is usual within a single outbreak.
    use: cgmlst-typing
combine_with:
  - use: cgmlst-typing
    why: Run both when the sequence type is needed for reporting and finer resolution is needed for grouping.
implementations:
  - name: mlst
    url: https://github.com/tseemann/mlst
  - name: PubMLST
    url: https://pubmlst.org/
---
Seven or so housekeeping loci are matched against a curated allele database, and the combination of allele numbers gives the sequence type. Because every laboratory uses the same scheme, the resulting label travels: it can be looked up in the literature and compared against records going back years.

Its resolution is coarse by design. Isolates in one outbreak are usually all the same sequence type, so MLST confirms that isolates belong to a lineage of interest but cannot separate them, which is why it accompanies rather than replaces a phylogeny. A novel allele or an incomplete profile is informative in itself and should be reported as such rather than left blank.

For plasmid work, the sequence type is what makes horizontal transfer visible: the same plasmid in isolates of different sequence types is the pattern that distinguishes transfer from clonal spread.
