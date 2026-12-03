---
title: Viral phylogenomic surveillance
summary: Determine how viral genomes are related to one another from whole-genome phylogenies, for lineage tracking, introductions, and transmission, including segmented viruses.
organisms: [RNA viruses, Segmented viruses]
inputs: [raw-reads, primer-scheme, reference-genome, collection-dates, contextual-samples, epi-data]
input_notes:
  primer-scheme: Only for amplicon libraries.
  contextual-samples: Genomes from outside the investigation, needed to judge whether the cases of interest group apart from the wider population.
result: A whole-genome phylogeny, pairwise distances, and an assessment of how closely the cases are related relative to the contextual genomes.
steps:
  - operation: sample-selection
    title: Sample selection
    summary: Select the cases under investigation together with contextual genomes.
    methods: [epidemiologically-informed-sample-selection]
  - operation: quality-assessment
    title: Read quality assessment
    summary: Review read quality and coverage across the genome.
    methods: [read-quality-assessment, contamination-screening]
    notes: >-
      Amplicon dropouts leave regions uncovered, which become ambiguous
      positions in the consensus. Record per-sample coverage, since it decides
      how much sequence is comparable between samples.
  - operation: read-preprocessing
    title: Read preprocessing
    summary: Trim adapters, low-quality bases, and amplicon primers where used.
    methods: [quality-and-adapter-trimming, amplicon-primer-trimming]
  - operation: genome-assembly-and-variant-calling
    title: Consensus genome generation
    summary: Produce one sequence per sample, or one per segment.
    methods: [reference-based-consensus-calling, de-novo-assembly]
    notes: For segmented viruses, produce one sequence per segment, whether by consensus calling against a reference for each segment or by assigning assembled contigs to segments.
  - operation: genome-alignment
    title: Genome alignment
    summary: Align the per-sample sequences, one alignment per segment.
    methods: [multiple-sequence-alignment]
    notes: Align each segment separately rather than concatenating segments.
  - operation: phylogenetic-inference
    title: Phylogenetic tree building
    summary: Build the tree, or one tree per segment.
    methods: [maximum-likelihood-phylogeny, time-scaled-phylogeny, bayesian-phylogeny]
    notes: >-
      Build one tree per segment for segmented viruses. Incongruent placements
      of the same sample across segment trees indicate possible reassortment.
  - operation: pairwise-distance-calculation
    title: Pairwise distance calculation
    summary: Calculate pairwise distances from the same alignment as the tree.
    methods: [snp-distance-matrix]
    optional: true
    notes: >-
      Useful alongside the tree for closely related samples. During fast spread
      identical genomes are common, so a small distance does not distinguish
      linked from unlinked cases on its own.
  - operation: visualization
    title: Visualization
    summary: Show the tree alongside the sample metadata.
    methods: [tree-trait-annotation]
    optional: true
    notes: >-
      Annotate the tree with collection date and location. For segmented
      genomes, annotate each segment tree, since a sample's position can differ
      between them.
  - operation: interpretation
    title: Interpretation
    summary: Assess relatedness against the contextual genomes and the epi data.
    methods: [threshold-and-epi-interpretation]
    optional: true
---
This protocol compares complete viral genomes to measure relatedness and reconstruct spread. It is distinct from targeted surveillance, such as tracking specific antiviral resistance mutations. Viral genomes are small and diverse enough to compare as complete sequences, so every variant type is kept, including indels.

Where the question is whether specific cases are linked, interpret the tree and
distances together with collection dates, locations, and exposures, and record
the sequencing assay, quality review, reference, alignment and filtering
choices, and tree and distance methods with the results.
