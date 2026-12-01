---
title: Quality assessment
order: 2
selection: multiple   # reads, contamination, and assemblies are assessed separately
summary: Decide whether the data for each sample is good enough for the analysis to say anything about it.
inputs: [Raw sequencing reads (FASTQ), Genome assemblies (method-dependent)]
outputs: [Quality metrics per sample, with pass and fail decisions]
---
Every later result is only as good as the data it came from, and a sample that fails here cannot be rescued downstream. This operation measures whether there are enough high-quality reads to cover the genome, whether the reads come from the organism they are supposed to, and whether an assembly matches what is expected for the species.

The product is not just a report. It is a list of samples that pass, samples that fail, and samples that need review, recorded with the analysis so that a case missing from the results can be told apart from a case that was never sequenced. Different questions are asked of reads and of assemblies, so a protocol may assess quality more than once.
