---
title: Read processing
order: 2
selection: multiple   # assessing and preparing reads are usually one pass over the data
summary: Assess the reads and prepare them for analysis, recording which samples are fit to use.
inputs: [Raw sequencing reads (FASTQ), short or long]
outputs: [Cleaned reads (FASTQ), quality metrics per sample, and the decision recorded for each]
---
Reads arrive with adapters, low-quality tails, primer sequence, and sometimes sequence from another organism. This operation covers both halves of dealing with that: measuring whether a sample has enough good sequence from the right organism to be worth analyzing, and producing the cleaned reads the rest of the analysis works from.

They are one operation because they are one pass over the data in practice. A tool such as fastp writes the trimmed reads and the quality report in a single invocation, and the metrics that decide whether to keep a sample come from the same pass that cleans it. Which parts apply depends on the assay: amplicon libraries need their primers removed, long reads are filtered by length and accuracy rather than trimmed, and contamination screening is worth running wherever a sample is meant to be a pure isolate.

The decision matters as much as the cleaned reads. Record for every sample whether it passed, failed, or was carried forward with a caveat, because a case missing from the results has to be distinguishable from a case that was never sequenced, and later counts need that distinction to report honest denominators.
