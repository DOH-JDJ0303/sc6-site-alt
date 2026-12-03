---
title: Fungal phylogenomic surveillance
summary: Determine how fungal isolates are related to one another from whole-genome SNP phylogenies, for cluster detection and outbreak investigation.
organisms: [Fungi]
inputs: [raw-reads, reference-genome, collection-dates, contextual-samples, epi-data, specimen-roster, typing-scheme]
input_notes:
  contextual-samples: Isolates from outside the investigation, needed to tell whether the cases of interest are closer to each other than to the wider population.
  collection-dates: Only if a time-scaled tree is wanted.
  specimen-roster: For the descriptive question, the eligible specimens with sample type and collection facility.
  typing-scheme: Only for the scheme-based subtyping route.
result: A whole-genome SNP phylogeny, pairwise SNP distances, and an assessment of how closely the cases are related relative to the contextual isolates.
steps:
  - operation: sample-selection
    title: Sample selection
    summary: Select the cases under investigation together with contextual isolates.
    methods: [epidemiologically-informed-sample-selection, criteria-based-specimen-selection]
    notes: >-
      Select cases with contextual isolates to judge relatedness, or every
      specimen meeting the inclusion criteria to describe a defined population.
  - operation: read-processing
    title: Read processing
    summary: Assess the reads and trim them, recording which isolates are fit to use.
    methods: [read-quality-assessment, contamination-screening, quality-and-adapter-trimming]
    notes: >-
      Assessing and trimming are usually one pass over the data. Diploid and
      hybrid species can show excess heterozygous calls for reasons other than
      contamination, so interpret a screening result together with the variant
      calls rather than on its own.
  - operation: genome-assembly-and-variant-calling
    title: Genome assembly
    summary: Assemble genomes for the steps that work from assembled sequence.
    methods: [de-novo-assembly]
    optional: true
    notes: >-
      Species identification and scheme-based subtyping both read assembled
      sequence rather than reads, and both are more accurate from it. Assemble
      even where nothing else in the protocol needs it, unless the data will not
      support an assembly. The variant calls made later remain the basis of the
      tree and the distances.
  - operation: species-identification
    title: Species identification
    summary: Establish the species from the assembly, falling back to reads where there is none.
    methods: [assembly-based-species-identification, read-based-taxonomic-classification]
    optional: true
    notes: >-
      Identify from the assembly wherever one exists: whole-genome identity
      resolves close relatives that reads leave ambiguous, and the species
      decides the scheme, the reference, the mask, and the distance expected
      between linked cases. Use read-based classification where no assembly
      could be produced, or to characterize a sample that looks mixed, and say
      which route produced each call.
  - operation: subtyping
    title: Subtyping
    summary: Group the samples, and label them where a clade scheme exists.
    methods: [distance-based-subtyping, scheme-based-subtyping]
    optional: true
    notes: >-
      Several fungal species of concern have named clades, and the clade label
      is often what a report has to state. Where no scheme exists, a
      distance-based grouping still bins a mixed collection before variant
      calling.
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
  - operation: interpretation
    title: Summary by sample type and facility
    summary: Count specimens by species and clade within each reporting group.
    methods: [stratified-count-summary]
    optional: true
    notes: >-
      For the descriptive question. Report eligible, analyzed, and successfully
      subtyped counts for every group.

---
This protocol compares whole genomes to measure relatedness between isolates. It is distinct from gene-targeted surveillance, such as detecting antifungal resistance mutations. Fungal genomes are larger and more repetitive than bacterial genomes, so masking duplicated regions of the reference is the key organism-specific step.

The tree and the distances are read together with the epidemiological data in
the final step. Record the sequencing assay, the quality review, the reference
and mask used, the alignment and filtering choices, and the tree and distance
methods alongside the results.

### Sequencing and analysis record

Record, alongside the results: the sequencing assay, the read quality review and
which isolates failed it, the reference and any mask applied, the subtyping basis
where samples were grouped — the scheme and its version, or the distance measure
and threshold — the variant calling approach, and the tree and distance methods
with their versions. Species-level expectations matter here too: note the species
each isolate was confirmed as, since the distances that indicate linked cases
differ between fungal species.
