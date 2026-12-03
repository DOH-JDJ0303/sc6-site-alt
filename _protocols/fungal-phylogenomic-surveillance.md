---
title: Fungal phylogenomic surveillance
summary: Determine how fungal isolates are related to one another from whole-genome SNP phylogenies, for cluster detection and outbreak investigation.
organisms: [Fungi]
inputs: [raw-reads, reference-genome, collection-dates, contextual-samples, epi-data]
input_notes:
  contextual-samples: Isolates from outside the investigation, needed to tell whether the cases of interest are closer to each other than to the wider population.
  collection-dates: Only if a time-scaled tree is wanted.
result: A whole-genome SNP phylogeny, pairwise SNP distances, and an assessment of how closely the cases are related relative to the contextual isolates.
steps:
  - operation: sample-selection
    title: Sample selection
    summary: Select the cases under investigation together with contextual isolates.
    methods: [epidemiologically-informed-sample-selection]
  - operation: quality-assessment
    title: Read quality assessment
    summary: Review read quality and screen for contamination.
    methods: [read-quality-assessment, contamination-screening]
    notes: >-
      Diploid and hybrid species can show excess heterozygous calls for reasons
      other than contamination, so interpret a screening result together with
      the variant calls rather than on its own.
  - operation: read-preprocessing
    title: Read preprocessing
    summary: Trim adapters and low-quality bases from the reads.
    methods: [quality-and-adapter-trimming]
  - operation: site-masking
    title: Site masking
    summary: Exclude repetitive and paralogous regions from the comparison.
    methods: [repeat-and-paralog-masking, custom-masking]
    optional: true
    notes: Gene duplication is common in fungal genomes, so repeat and paralog masking is recommended for most species.
  - operation: genome-assembly-and-variant-calling
    title: Variant calling
    summary: Call variants across the samples and produce the SNP alignment.
    methods: [reference-based-snp-calling, reference-free-snp-calling]
    notes: For diploid species, use a ploidy-aware variant caller and decide how heterozygous sites will be represented.
  - operation: phylogenetic-inference
    title: Phylogenetic tree building
    summary: Build the tree from the masked SNP alignment.
    methods: [maximum-likelihood-phylogeny, time-scaled-phylogeny]
  - operation: pairwise-distance-calculation
    title: Pairwise distance calculation
    summary: Calculate pairwise SNP distances from the same alignment.
    methods: [snp-distance-matrix]
  - operation: visualization
    title: Visualization
    summary: Show the tree alongside the sample metadata.
    methods: [tree-trait-annotation]
    optional: true
    notes: >-
      Annotate the tree with collection date, location, and facility. For
      species where clade schemes exist, the clade label can be shown here
      too.
  - operation: interpretation
    title: Interpretation
    summary: Assess relatedness against the contextual isolates and the epi data.
    methods: [threshold-and-epi-interpretation]
    notes: >-
      Distances that indicate linked cases vary widely between fungal species.
      Use published values for your species where they exist, and judge them
      against the distances seen among your own contextual isolates.
---
This protocol compares whole genomes to measure relatedness between isolates. It is distinct from gene-targeted surveillance, such as detecting antifungal resistance mutations. Fungal genomes are larger and more repetitive than bacterial genomes, so masking duplicated regions of the reference is the key organism-specific step.

The tree and the distances are read together with the epidemiological data in
the final step. Record the sequencing assay, the quality review, the reference
and mask used, the alignment and filtering choices, and the tree and distance
methods alongside the results.
