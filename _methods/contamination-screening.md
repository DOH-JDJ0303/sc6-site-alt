---
title: Contamination screening
operation: quality-assessment
requires:
  - [raw-reads, clean-reads, long-reads, clean-long-reads]   # any one: short or long reads
produces: [qc-report]
summary: Check each read set for sequence from other organisms before it is treated as a single genome.
use_when:
  - The sample is meant to be a pure isolate, such as a cultured bacterium or fungus.
  - Assembly or variant calling behaves unexpectedly, for example excess heterozygous calls or an oversized assembly.
avoid_when:
  - when: You need the species assignment itself rather than a purity check.
    use: read-based-taxonomic-classification
  - The sample is deliberately metagenomic, where mixed organisms are expected.
combine_with:
  - use: read-quality-assessment
    why: Run both. A contaminated library can have excellent quality metrics.
implementations:
  - name: Kraken2
    url: https://github.com/DerrickWood/kraken2
  - name: Mash screen
    url: https://github.com/marbl/Mash
---
Reads are compared against a broad reference database and summarized by the fraction assigned to each taxon. A pure isolate shows a large majority assigned to one species, with the rest unassigned or spread thinly.

Two patterns deserve different responses. A substantial second species usually means a mixed culture or a cross-contaminated library, and the sample should be resolved in the laboratory rather than analyzed. A small fraction of another organism is often index hopping or database artifact, and matters most when it is the same species as other samples on the run, because that cannot be told apart from true contamination by sequence alone.

The same screen often produces a usable species assignment, but the two uses are distinct: screening asks whether the read set is one organism, identification asks which.

> **Placeholder.** The reference database, its version, and the fraction of off-target reads that triggers review or exclusion are still to be defined locally.
