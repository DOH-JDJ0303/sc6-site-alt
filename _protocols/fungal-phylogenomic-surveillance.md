---
title: Fungal phylogenomic surveillance
summary: Determine how fungal isolates are related to one another from whole-genome SNP phylogenies, for cluster detection and outbreak investigation.
organisms: [Fungi]
inputs: [raw-reads, reference-genome, collection-dates, contextual-samples, epi-data, specimen-roster, typing-scheme]
input_notes:
  contextual-samples: Isolates external to the investigation, required to establish whether the cases are more closely related to each other than to the wider population.
  collection-dates: Required only for a time-scaled phylogeny.
  specimen-roster: Required for descriptive analysis; the eligible specimens with sample type and collection facility.
  typing-scheme: Required only for scheme-based subtyping.
result: A whole-genome SNP phylogeny, pairwise SNP distances, and an assessment of relatedness among the cases relative to the contextual isolates.
steps:
  - operation: sample-selection
    summary: Select the cases under investigation with contextual isolates.
    methods: [epidemiologically-informed-sample-selection, criteria-based-specimen-selection]
    notes: >-
      The selection method should be determined by the objective of the
      analysis, as sample composition constrains the conclusions that can be
      drawn. Select the method accordingly and document the criteria applied.
  - operation: read-processing
    methods: [read-quality-assessment, contamination-screening, quality-and-adapter-trimming]
    notes: >-
      Assessment and trimming are performed in a single pass. In diploid and
      hybrid species, excess heterozygous calls arise from causes other than
      contamination, so interpret screening results together with the variant
      calls.
  - operation: genome-assembly-and-variant-calling
    title: Genome assembly
    summary: Assemble genomes for the steps requiring assembled sequence.
    methods: [de-novo-assembly]
    optional: true
    notes: >-
      Species identification and scheme-based subtyping require assembled
      sequence and are more accurate from it than from reads, so assembly is
      recommended unless the data will not support one. The variant calls made
      later remain the basis of the phylogeny and the distances.
  - operation: species-identification
    summary: Assign the species from the assembly where available, otherwise from reads.
    methods: [assembly-based-species-identification, read-based-taxonomic-classification]
    optional: true
    notes: >-
      The species determines the clade scheme, the reference, the mask, and the
      distance expected between linked cases. Whole-genome identity resolves
      close relatives that read-based classification leaves ambiguous;
      read-based classification applies where no assembly is available or a
      mixed sample requires characterization. Record the route used for each
      call.
  - operation: subtyping
    summary: Assign subtypes, with clade labels where a scheme exists.
    methods: [distance-based-subtyping, scheme-based-subtyping]
    optional: true
    notes: >-
      Named clades exist for several fungal species of concern and are commonly
      required for reporting. Where no scheme exists, distance-based grouping
      bins a mixed collection before variant calling.
  - operation: site-masking
    summary: Exclude repetitive and paralogous regions from the comparison.
    methods: [repeat-and-paralog-masking, custom-masking]
    optional: true
    notes: Gene duplication is common in fungal genomes; repeat and paralog masking is recommended for most species.
  - operation: genome-assembly-and-variant-calling
    title: Variant calling
    summary: Call variants across the samples and produce the SNP alignment.
    methods: [reference-based-snp-calling, reference-free-snp-calling]
    notes: For diploid species, use a ploidy-aware variant caller and define the representation of heterozygous sites.
  - operation: phylogenetic-inference
    summary: Infer the tree from the masked SNP alignment.
    methods: [maximum-likelihood-phylogeny, time-scaled-phylogeny]
  - operation: pairwise-distance-calculation
    summary: Calculate pairwise SNP distances from the same alignment.
    methods: [snp-distance-matrix]
  - operation: visualization
    summary: Display the phylogeny with sample metadata.
    methods: [tree-trait-annotation]
    optional: true
    notes: >-
      Annotate the tree with collection date, location, and facility, and with
      the clade label where a scheme exists.
  - operation: summary-and-interpretation
    methods: [threshold-and-epi-interpretation, stratified-count-summary]
    notes: >-
      Select the products the analysis requires. Distances indicating linked
      cases vary between fungal species; apply published values where available
      and assess them against the distances among the contextual isolates. Group
      summaries report counts by sample type and facility with their
      denominators.

---

This protocol measures relatedness between fungal isolates by whole-genome comparison. It is distinct from gene-targeted surveillance, such as the detection of antifungal resistance mutations. Fungal genomes are larger and more repetitive than bacterial genomes, and masking duplicated regions of the reference is the principal organism-specific requirement.

The phylogeny and the distances are interpreted together with the epidemiological data in the final step. Neither establishes transmission on its own.

### Sequencing and analysis record

Record with the results: the sequencing assay; the read assessment outcome, including isolates excluded; the reference and any mask applied; the subtyping basis where samples were grouped, being either the scheme and its version or the distance measure and threshold; the variant calling approach; and the phylogenetic and distance methods with their versions. Record the species confirmed for each isolate, as the distances indicating linked cases differ between fungal species.
