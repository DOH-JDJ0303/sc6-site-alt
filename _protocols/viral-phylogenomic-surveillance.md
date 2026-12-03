---
title: Viral phylogenomic surveillance
summary: Determine how viral genomes are related to one another from whole-genome phylogenies, for lineage tracking, introductions, and transmission, including segmented viruses.
organisms: [RNA viruses, Segmented viruses]
inputs: [raw-reads, primer-scheme, reference-genome, collection-dates, contextual-samples, epi-data, specimen-roster, typing-scheme]
input_notes:
  primer-scheme: Only for amplicon libraries.
  specimen-roster: For the descriptive question, the eligible specimens with sample type and collection facility.
  typing-scheme: The clade or lineage dataset, for the scheme-based subtyping route. Record its version with the calls.
  contextual-samples: Genomes from outside the investigation, needed to judge whether the cases of interest group apart from the wider population.
result: A whole-genome phylogeny, pairwise distances, and an assessment of how closely the cases are related relative to the contextual genomes.
steps:
  - operation: sample-selection
    title: Sample selection
    summary: Select the cases under investigation together with contextual genomes.
    methods: [epidemiologically-informed-sample-selection, criteria-based-specimen-selection]
    notes: >-
      Select cases with contextual genomes to judge relatedness, or every
      specimen meeting the inclusion criteria to describe a defined population.
  - operation: read-processing
    title: Read processing
    summary: Assess the reads and trim adapters and primers, recording coverage per sample.
    methods: [read-quality-assessment, contamination-screening, quality-and-adapter-trimming, amplicon-primer-trimming]
    notes: >-
      Assessing and trimming are one pass over the data. Amplicon dropouts
      leave regions uncovered, which become ambiguous positions in the
      consensus, so record per-sample coverage here: it decides how much
      sequence is comparable between samples. Trim primers for amplicon
      libraries, or primer-derived variants will appear as real ones.
  - operation: species-identification
    title: Species identification
    summary: Confirm which virus the reads came from.
    methods: [read-based-taxonomic-classification]
    optional: true
    notes: >-
      Usually unnecessary for a targeted assay, where the amplicon scheme fixes
      the target. Worth running for metagenomic or untargeted sequencing, and
      where co-infection would change the interpretation. Reads are the route
      here because this protocol produces consensus genomes rather than
      assemblies; where a de novo assembly is produced, identify from it
      instead.
  - operation: genome-assembly-and-variant-calling
    title: Consensus genome generation
    summary: Produce one sequence per sample, or one per segment.
    methods: [reference-based-consensus-calling, de-novo-assembly]
    notes: For segmented viruses, produce one sequence per segment, whether by consensus calling against a reference for each segment or by assigning assembled contigs to segments.
  - operation: subtyping
    title: Subtyping
    summary: Assign the clade or lineage each consensus genome belongs to.
    methods: [scheme-based-subtyping, distance-based-subtyping]
    optional: true
    notes: >-
      The clade or lineage label is usually what reporting requires, and it is
      assigned per sample from the consensus genome, which the previous step
      produced. Choosing the dataset is part of the method. A sample with missing data
      at scheme-defining positions may be assigned to a parent group or left
      unassigned; report that as unassigned, not as a different clade.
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
  - operation: interpretation
    title: Summary by sample type and facility
    summary: Count specimens by species and clade within each reporting group.
    methods: [stratified-count-summary]
    optional: true
    notes: >-
      For the descriptive question. Report eligible, analyzed, and successfully
      subtyped counts for every group.

---
This protocol compares complete viral genomes to measure relatedness and reconstruct spread. It is distinct from targeted surveillance, such as tracking specific antiviral resistance mutations. Viral genomes are small and diverse enough to compare as complete sequences, so every variant type is kept, including indels.

Where the question is whether specific cases are linked, interpret the tree and
distances together with collection dates, locations, and exposures, and record
the sequencing assay, quality review, reference, alignment and filtering
choices, and tree and distance methods with the results.

### Sequencing and analysis record

Record, alongside the results: the sequencing assay and amplicon scheme, the read
quality review and per-sample coverage, the reference used for consensus calling
and the thresholds applied to ambiguous positions, the clade or lineage dataset
and its version, and the alignment, tree, and distance methods with their
versions. For segmented genomes, record which segments were analyzed and
whether each tree was built separately.
