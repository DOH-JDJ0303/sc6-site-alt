---
title: Quality and adapter trimming
operation: read-processing
requires: [raw-reads]
produces: [clean-reads]
summary: Trim adapter sequence and low-quality bases from reads.
avoid_when:
  - when: The reads are long reads from Nanopore or PacBio, which are filtered by length and accuracy rather than trimmed.
    use: long-read-filtering
combine_with:
  - use: read-quality-assessment
    why: One pass of a tool such as fastp writes the trimmed reads and the quality report together, so this is usually the same invocation rather than a second one.
use_when:
  - Reads may contain adapter sequence, which is true of almost all Illumina libraries.
  - Base quality drops toward read ends or varies between runs.
  - The library is shotgun (whole-genome or metagenomic) or amplicon-based. Apply it in both cases.
combine_with:
  - use: amplicon-primer-trimming
    why: Required in addition for amplicon libraries, because quality trimming does not remove primer sequence.
implementations:
  - name: fastp
    url: https://github.com/OpenGene/fastp
  - name: Trimmomatic
    url: https://github.com/usadellab/Trimmomatic
---
Reads are scanned for adapter sequence, trimmed with a sliding quality window, and discarded if they fall below a minimum length. When combined with primer trimming, apply quality and adapter trimming first.
