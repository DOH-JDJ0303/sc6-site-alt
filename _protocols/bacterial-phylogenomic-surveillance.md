---
title: Bacterial phylogenomic surveillance
summary: Determine how bacterial isolates are related to one another from whole-genome SNP phylogenies and pairwise SNP distances, for cluster detection and outbreak investigation.
organisms: [Bacteria]
inputs: [raw-reads, candidate-references, contextual-samples, epi-data]
input_notes:
  candidate-references: Only if a reference-based method is used.
result: A whole-genome SNP phylogeny and pairwise SNP distances showing how the isolates are related.
steps:
  - operation: sample-selection
    title: Sample selection
    summary: Select the samples to include in the analysis.
    methods: [epidemiologically-informed-sample-selection]
  - operation: quality-assessment
    title: Read quality assessment
    summary: Confirm each isolate has enough high-quality sequence from one organism.
    methods: [read-quality-assessment, contamination-screening]
    notes: >-
      Flag failed, mixed, or contaminated isolates before they reach variant
      calling. A contaminated read set inflates distances and can place an
      isolate outside a cluster it belongs to.
  - operation: species-identification
    title: Species identification
    summary: Confirm the species before choosing a reference.
    methods: [read-based-taxonomic-classification]
    optional: true
    notes: >-
      Recommended whenever the species was assigned presumptively in the
      laboratory, since the reference, the mask, and the distance expected
      between linked cases all follow from it.
  - operation: reference-selection
    title: Reference selection
    summary: Select a reference genome. Required by reference-based SNP calling.
    optional: true
    notes: >-
      Skip this step only if you intend to use reference-free SNP calling. Site
      masking, reference-based SNP calling, and recombination filtering all
      work from a reference and become unavailable without one.
  - operation: site-masking
    title: Site masking
    summary: Exclude problematic regions of the reference.
    methods: [mobile-element-masking, repeat-and-paralog-masking, custom-masking]
    optional: true
    notes: Recommended for most bacterial references.
  - operation: read-preprocessing
    title: Read preprocessing
    summary: Trim adapters and low-quality bases.
    methods: [quality-and-adapter-trimming]
  - operation: genome-assembly-and-variant-calling
    title: Variant calling
    summary: Call SNPs against a reference, or directly between samples.
    methods: [reference-based-snp-calling, reference-free-snp-calling]
    notes: >-
      Choose one. Reference-based calling keeps genome positions, which later
      steps need for recombination filtering; reference-free calling needs no
      reference but keeps only variable sites.
  - operation: recombination-filtering
    title: Recombination filtering
    summary: Mask recombinant regions. Requires reference-based SNP calling.
    methods: [iterative-recombination-detection]
    optional: true
    notes: >-
      Strongly recommended for most bacterial species. Skipping is reasonable
      only for largely clonal species with little recombination.
  - operation: genome-assembly-and-variant-calling
    title: Assembly for typing
    summary: Assemble genomes when a typing scheme needs them.
    methods: [de-novo-assembly]
    optional: true
    notes: >-
      Needed only for schemes that work from assemblies, such as cgMLST. The
      variant calls above remain the basis of the tree and the distances.
  - operation: genome-typing
    title: Strain typing
    summary: Assign the type labels the results will be reported with.
    methods: [mlst-typing, cgmlst-typing]
    optional: true
    notes: >-
      MLST gives the sequence type that reports and historical records use, and
      runs from reads. cgMLST needs an assembly and offers a second, additive
      route to grouping: profiles stay comparable as isolates are added later,
      without realigning the earlier ones. Neither replaces the tree.
  - operation: phylogenetic-inference
    title: Phylogenetic tree building
    summary: Build a maximum likelihood tree.
    methods: [maximum-likelihood-phylogeny]
  - operation: pairwise-distance-calculation
    title: Pairwise distance calculation
    summary: Calculate pairwise SNP distances.
    methods: [snp-distance-matrix]
    notes: >-
      Calculate distances from the same alignment the tree was built from, so
      the two results describe the same data.
  - operation: visualization
    title: Visualization
    summary: Show the tree alongside the metadata and any type calls.
    methods: [tree-trait-annotation]
    optional: true
    notes: >-
      Annotating the tree with facility, unit, or collection period is often
      what makes a cluster legible to the people acting on it. Distinguish
      samples with missing data from samples where a trait was absent.
  - operation: interpretation
    title: Interpretation
    summary: Identify epidemiologically and genomically linked cases.
    methods: [threshold-and-epi-interpretation]
---
This protocol compares whole genomes to measure relatedness between isolates. It is distinct from gene-targeted surveillance, such as detecting and tracking antimicrobial resistance genes. Bacteria recombine frequently, so the core SNP alignment is filtered for recombination before the final tree is built.

Both results depend on how much of each genome could be compared, so the core alignment size is reported with them.

The analysis produces two results that are read together: a phylogeny showing which isolates group, and a matrix of pairwise SNP distances showing how close the members of a group are. Neither establishes transmission on its own, so the final step combines them with the epidemiological data.

### Sequencing and analysis record

Record, alongside the results: the sequencing assay, the quality review and which
isolates failed it, the reference or assembly approach, the alignment and
filtering choices, and the tree and distance methods with their versions.
Document any species-specific criteria used to interpret groups. Distances from
two pipelines, or from one pipeline with a different reference, are not
interchangeable, so these details are what make a result comparable with the
next investigation.
