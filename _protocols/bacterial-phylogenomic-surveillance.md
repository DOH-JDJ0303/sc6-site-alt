---
title: Bacterial phylogenomic surveillance
summary: Determine how bacterial isolates are related to one another from whole-genome SNP phylogenies and pairwise SNP distances, for cluster detection and outbreak investigation.
organisms: [Bacteria]
inputs: [raw-reads, candidate-references, contextual-samples, epi-data, specimen-roster, typing-scheme]
input_notes:
  candidate-references: Only if a reference-based method is used.
  contextual-samples: For the relatedness question, isolates from outside the investigation to judge the cases against.
  specimen-roster: For the descriptive question, the eligible specimens with sample type and collection facility. This is the denominator the group summary is reported against.
  typing-scheme: Only for the scheme-based subtyping route, which chooses among the schemes available for the species.
result: A whole-genome SNP phylogeny and pairwise SNP distances showing how the isolates are related, with subtypes where a grouping was assigned, and optionally a table of what was found by sample type and collection facility.
steps:
  - operation: sample-selection
    title: Sample selection
    summary: Select the samples to include in the analysis.
    methods: [epidemiologically-informed-sample-selection, criteria-based-specimen-selection]
    notes: >-
      Which method applies follows from the question. To judge whether cases are
      related, select them together with contextual isolates to compare against.
      To describe what was found across a defined population, select every
      specimen meeting the inclusion criteria from the roster, so the counts have
      a defensible denominator.
  - operation: read-processing
    title: Read processing
    summary: Assess the reads and trim them, recording which isolates are fit to use.
    methods: [read-quality-assessment, contamination-screening, quality-and-adapter-trimming]
    notes: >-
      Assessing and trimming are one pass over the data: a tool such as fastp
      writes the cleaned reads and the quality report together. Flag failed,
      mixed, or contaminated isolates here rather than dropping them silently,
      since a contaminated read set inflates distances and can place an isolate
      outside a cluster it belongs to.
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
    summary: Group the samples into subtypes before choosing a reference for each group.
    methods: [distance-based-subtyping, scheme-based-subtyping]
    optional: true
    notes: >-
      Strongly recommended for any collection spanning more than one lineage,
      because the groups formed here decide which reference each group is
      analyzed against. Distance-based grouping needs no scheme and adapts to
      the diversity present; a scheme gives labels that other laboratories and
      historical records share. Both can be used together. Skip only when the
      collection is already known to be one closely related group.
  - operation: reference-selection
    title: Reference selection
    summary: Select a reference genome for each group. Required by reference-based SNP calling.
    methods: [lineage-matched-reference-selection, distance-based-reference-screening]
    optional: true
    notes: >-
      Choose the reference per subtype, not per collection: a reference that maps
      well across one group may map poorly across another, and analyzing groups
      separately is the point of having subtyped them. Skip this step only if you
      intend to use reference-free SNP calling. Site masking, reference-based SNP
      calling, and recombination filtering all work from a reference and become
      unavailable without one.
  - operation: site-masking
    title: Site masking
    summary: Exclude problematic regions of the reference.
    methods: [mobile-element-masking, repeat-and-paralog-masking, custom-masking]
    optional: true
    notes: Recommended for most bacterial references.
  - operation: genome-assembly-and-variant-calling
    title: Variant calling
    summary: Call SNPs against a reference, or directly between samples.
    methods: [reference-based-snp-calling, reference-free-snp-calling]
    notes: >-
      Choose one. Reference-based calling keeps genome positions, which later
      steps need for recombination filtering; reference-free calling needs no
      reference but keeps only variable sites. Call variants within a subtype
      rather than across the whole collection, so the shared core is not reduced
      to whatever the most distant samples have in common.
  - operation: recombination-filtering
    title: Recombination filtering
    summary: Mask recombinant regions. Requires reference-based SNP calling.
    methods: [iterative-recombination-detection]
    optional: true
    notes: >-
      Strongly recommended for most bacterial species. Skipping is reasonable
      only for largely clonal species with little recombination.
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
      the two results describe the same data. Distances from two subtypes
      analyzed against different references are not comparable with each other.
  - operation: visualization
    title: Visualization
    summary: Show the tree alongside the metadata and any subtype calls.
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
    optional: true
    notes: >-
      For the relatedness question. A purely descriptive analysis can end at the
      group summary below instead, having still built the tree and distances.
  - operation: interpretation
    title: Summary by sample type and facility
    summary: Count specimens by species and subtype within each reporting group.
    methods: [stratified-count-summary]
    optional: true
    notes: >-
      For the descriptive question: what was found, in what kinds of specimen,
      and where. Report eligible, analyzed, and successfully subtyped counts for
      every group, and read differences between groups against how many
      specimens each contributed.

---
This protocol compares whole genomes to measure relatedness between isolates. It is distinct from gene-targeted surveillance, such as detecting and tracking antimicrobial resistance genes. Bacteria recombine frequently, so the core SNP alignment is filtered for recombination before the final tree is built.

It serves two questions along one path. The relatedness question — are these cases related to each other — ends at the interpretation step. The descriptive question — what species and subtypes were found, in what sample types and facilities — selects from the specimen roster at the start and ends at the group summary instead. Both run the same required spine, tree and distances included: the descriptive route differs in how it selects samples and what it reports, not in how much of the analysis it skips. The tree earns its place there too, since it is what resolves a specimen that subtyping cannot place.

Assembly and species identification come first, because the species decides the scheme a subtype is assigned from, and an assembly is what both a species call and a scheme-based call are read from accurately. Subtyping then comes before reference selection, because the groups it forms decide which reference each group is analyzed against. Reference-based SNP calling compares samples against one reference, and a reference only maps well across closely related samples: run on a collection spanning several lineages, the shared core shrinks to what the most distant samples have in common, and the distances that come out of it understate the differences they are meant to measure. Subtype first, then analyze each group against a reference matched to it, and keep in mind that distances from two groups analyzed against different references are not comparable with each other.

Both results depend on how much of each genome could be compared, so the core alignment size is reported with them.

The analysis produces two results that are read together: a phylogeny showing which isolates group, and a matrix of pairwise SNP distances showing how close the members of a group are. Neither establishes transmission on its own, so the final step combines them with the epidemiological data.

The roster-based selection, subtyping, and group summary steps come from a protocol outline contributed by Andrew Lang.

### Sequencing and analysis record

Record, alongside the results: the sequencing assay, the quality review and which
isolates failed it, the subtyping basis — the scheme and its version, or the
distance measure and threshold — the reference or assembly approach, the
alignment and filtering choices, and the tree and distance methods with their
versions.
Document any species-specific criteria used to interpret groups. Distances from
two pipelines, or from one pipeline with a different reference, are not
interchangeable, so these details are what make a result comparable with the
next investigation.
