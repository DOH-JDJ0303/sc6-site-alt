---
title: Assembly quality assessment
operation: quality-assessment
requires: [genome-assemblies]
produces: [qc-report]
summary: Confirm each assembly matches the expected genome size and is contiguous enough for the comparisons that follow.
use_when:
  - A step produced de novo or hybrid assemblies that later steps will compare, type, or search.
  - You are about to extract plasmids or call resistance genes from assemblies, both of which depend on contiguity.
avoid_when:
  - when: No assembly was produced, because the analysis called variants against a reference instead.
    use: read-quality-assessment
combine_with:
  - use: read-quality-assessment
    why: Assess the reads first, so a poor assembly can be traced to poor input rather than to the assembler.
implementations:
  - name: QUAST
    url: https://github.com/ablab/quast
  - name: CheckM2
    url: https://github.com/chklovski/CheckM2
---
Total length, contig count, N50, and GC content are compared against what is expected for the identified species. An assembly much larger than expected suggests contamination or uncollapsed duplication; one much smaller suggests insufficient depth or a wrong species assignment.

Contiguity matters for more than tidiness. A gene split across two contigs can be missed by a resistance gene search, and plasmid contigs cannot be assigned confidently in a highly fragmented assembly, which is why hybrid assemblies are preferred when plasmids are the subject.

> **Placeholder.** Expected genome sizes per species and the contiguity needed for downstream steps are still to be defined locally.
