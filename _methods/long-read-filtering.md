---
title: Long-read filtering
operation: read-preprocessing
requires: [long-reads]
produces: [clean-long-reads]
summary: Remove the shortest and least accurate long reads before assembly.
use_when:
  - Long reads will be assembled, on their own or with short reads.
  - The run contains many short or low-quality long reads, which is common and varies between runs.
avoid_when:
  - when: The reads are short-read data needing adapter and quality trimming.
    use: quality-and-adapter-trimming
combine_with:
  - use: quality-and-adapter-trimming
    why: Apply each to its own read set when a hybrid assembly will use both.
implementations:
  - name: Filtlong
    url: https://github.com/rrwick/Filtlong
  - name: nanoq
    url: https://github.com/esteinig/nanoq
  - name: chopper
    url: https://github.com/wdecoster/chopper
---
Reads below a length and quality floor are discarded, and the set can be capped at a target depth that keeps the longest, most accurate reads.

Filtering matters more for long reads than trimming does for short ones, because a few poor reads have an outsized effect: they fragment an assembly and introduce errors that persist into the consensus. Length is what resolves the repeats that fragment plasmid assemblies, so prefer keeping long reads over keeping many.

Over-filtering has its own cost. Cutting depth too far loses the coverage an assembler needs to resolve a small plasmid, which is present at a different copy number from the chromosome. Record the thresholds and the depth retained per sample.

> **Placeholder.** Minimum read length and quality, and any depth cap, are still to be defined locally and depend on the platform.
