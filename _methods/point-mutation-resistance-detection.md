---
title: Resistance mutation detection
operation: amr-gene-detection
requires:
  - [genome-assemblies, full-alignment, snp-alignment]   # any one: assemblies or variant calls
  - amr-database
produces: [amr-mutation-calls]
summary: Check the specific positions where known mutations confer resistance, and record whether each could be evaluated.
use_when:
  - Resistance in the species is conferred by point mutations in chromosomal genes, as in Mycobacterium tuberculosis or many antifungal targets.
  - A curated catalogue of resistance-associated mutations exists for the species.
  - A reportable result has to state that a position was checked and found wild type, not merely that no mutation was reported.
avoid_when:
  - when: Resistance in this species is carried on acquired genes and no mutation catalogue applies.
    use: acquired-amr-gene-detection
combine_with:
  - use: acquired-amr-gene-detection
    why: Run both where acquired genes and resistance mutations both occur, and report the two kinds of finding separately.
implementations:
  - name: AMRFinderPlus (point mutations)
    url: https://github.com/ncbi/amr
  - name: TBProfiler
    url: https://github.com/jodyphelan/TBProfiler
---
Each catalogued position is examined in the isolate's sequence or variant calls and reported as wild type, mutant, or not evaluable. The third category is as important as the other two: a position with no coverage supports no conclusion, and reporting it as wild type would turn missing data into evidence of susceptibility.

Interpretation rests on the catalogue. Only mutations with established resistance associations should be reported as such; a novel change at a known locus is a finding to flag, not to interpret. Where catalogues grade confidence, carry that grading into the report.

Keep these results separate from acquired gene detections throughout. The two have different evidence bases and different failure modes, and merging them into a single resistance list hides which is which.

> **Placeholder.** The mutation catalogue and version, the depth required to call a position evaluable, and the reporting rules for novel or low-confidence changes are still to be defined locally.
