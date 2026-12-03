---
title: Read quality assessment
operation: read-processing
requires:
  - [raw-reads, clean-reads, long-reads, clean-long-reads]   # any one: short or long reads, before or after preprocessing
produces: [qc-report]
summary: Check that each sample has enough high-quality sequence to cover the genome before it is used.
use_when:
  - Always, as the first check on any new sequencing run.
  - Long-read data is involved, where read length and accuracy vary far more between runs than for short reads.
  - You need to state which samples were excluded from an analysis and why.
avoid_when:
  - when: The concern is whether the reads come from the expected organism rather than their quality.
    use: contamination-screening
combine_with:
  - use: contamination-screening
    why: Run both on the same reads. Good quality metrics say nothing about whether the reads are from the right organism.
implementations:
  - name: FastQC
    url: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
  - name: fastp (report mode)
    url: https://github.com/OpenGene/fastp
  - name: MultiQC (aggregating reports across samples)
    url: https://multiqc.info/
---
Read counts, base quality distributions, read length, duplication, and adapter content are summarized per sample, and the summaries are compared across the run so an outlier is visible against its peers.

What matters is depth over the genome, not read count alone. Estimate it from the total bases passing quality divided by the expected genome size for the species, and judge evenness too: a sample can reach adequate average depth while leaving regions uncovered, which later shows up as missing positions dropped from a core alignment.

Long reads are assessed on the same principle but different numbers: the read length distribution and the per-read accuracy matter more than per-base quality, and N50 of the read set predicts whether an assembly will resolve repeats and plasmids.

Assembled data needs its own check afterwards, since reads that pass here can still assemble poorly; that is assembly assessment, a separate operation.

Record the decision for every sample, not just the metrics. A sample that failed, was re-sequenced, or was carried forward with a caveat each needs to be identifiable later.

> **Placeholder.** Minimum depth, quality, and evenness thresholds, and the rules for repeating or excluding a sample, are still to be defined locally.
