---
title: Species and clade characterization by sample type and facility
summary: Identify the species and, where a scheme applies, the clade or lineage of each specimen in an investigation, then report what was found by sample type and collection facility with the denominators behind each count.
organisms: [Bacteria, Fungi, Viruses]
inputs: [raw-reads, specimen-roster, candidate-references, typing-scheme, primer-scheme]
input_notes:
  specimen-roster: The eligible specimens with collection date, sample type, and collection facility. This is what the final counts are reported against.
  candidate-references: Only if a reference-based method is used.
  typing-scheme: Only if clade, lineage, subtype, or sequence type assignment is needed.
  primer-scheme: Only for amplicon libraries.
result: A table of observed species and clades by sample type and collection facility, with specimen counts, the typing scheme used, and the number assessed in each group. Unassigned results and groups with no analyzed specimens appear explicitly, so the distribution can be read against sampling and typing coverage.
submitter:
  name: Andrew Lang
  github: AndrewLangVT
steps:
  - operation: sample-selection
    title: Sample selection
    summary: Select the eligible specimens and reconcile repeat runs.
    methods: [criteria-based-specimen-selection]
    notes: >-
      Work from the roster, not from what was sequenced, and keep the metadata
      needed for reporting attached to each specimen. Specimens that are
      eligible but unsequenced have to be identifiable at the end.
  - operation: quality-assessment
    title: Read quality assessment
    summary: Review raw-read quality and record the failures.
    methods: [read-quality-assessment, contamination-screening]
  - operation: read-preprocessing
    title: Read preprocessing
    summary: Preprocess reads as the assay requires.
    methods: [quality-and-adapter-trimming, amplicon-primer-trimming]
  - operation: species-identification
    title: Species identification
    summary: Assign the species and flag mixed or unresolved results.
    methods: [read-based-taxonomic-classification]
    notes: >-
      Read-based classification runs before assembly and applies to every
      specimen uniformly. Where it returns a genus or splits a specimen between
      close relatives, confirm it in the species confirmation step after
      assembly.
  - operation: reference-selection
    title: Reference selection
    summary: Choose a reference genome for the confirmed species.
    methods: [lineage-matched-reference-selection, distance-based-reference-screening]
    optional: true
    notes: >-
      Required when a later step is reference-based, such as consensus calling
      or site masking. Skip for a purely assembly-based route.
  - operation: reference-selection
    title: Typing scheme selection
    summary: Choose the scheme that clade, lineage, or type calls will come from.
    methods: [typing-scheme-selection]
    optional: true
    notes: >-
      Required when the next steps assign types. This is a separate decision
      from the reference, and an analysis often needs both.
  - operation: site-masking
    title: Site masking
    summary: Exclude documented unreliable regions of the reference.
    methods: [repeat-and-paralog-masking, mobile-element-masking, custom-masking]
    optional: true
    notes: >-
      Only when the chosen reference-based comparison calls for it. Carry the
      same mask into every downstream comparison so results stay comparable.
  - operation: genome-assembly-and-variant-calling
    title: Assembly, consensus, or variant calling
    summary: Produce the sequence data the typing or tree method needs.
    methods: [reference-based-consensus-calling, de-novo-assembly, hybrid-genome-assembly, reference-based-snp-calling]
    notes: >-
      Choose by organism and by what the next steps require. Consensus genomes
      suit viruses and most clade schemes; assemblies suit bacterial and fungal
      typing schemes; reference-based SNP calling suits phylogenetic comparison
      of large genomes.
  - operation: species-identification
    title: Species confirmation from assemblies
    summary: Resolve the species calls that reads alone left ambiguous.
    methods: [assembly-based-species-identification]
    optional: true
    notes: >-
      Use where read-based classification returned a genus or split a specimen
      between close relatives, and record which specimens needed it. Requires
      an assembly from the previous step.
  - operation: genome-typing
    title: Clade, lineage, or subtype assignment
    summary: Label specimens that have sufficient data, and record the call status.
    methods: [clade-lineage-assignment, mlst-typing, cgmlst-typing]
    notes: >-
      Record the scheme, its version, and whether a call could be made for each
      specimen. An unassigned result is reported as unassigned, not as absence
      of the clade.
  - operation: genome-alignment
    title: Genome alignment
    summary: Align per-sample sequences before tree building.
    methods: [multiple-sequence-alignment, core-gene-alignment]
    optional: true
    notes: >-
      Needed only if the previous step produced one sequence per sample and a
      tree is wanted. Reference-based SNP calling already produces an alignment.
  - operation: phylogenetic-inference
    title: Phylogenetic tree building
    summary: Place specimens phylogenetically when typing does not resolve a grouping.
    methods: [maximum-likelihood-phylogeny]
    optional: true
    notes: >-
      Include suitable comparison genomes when the question requires
      phylogenetic placement rather than a scheme label.
  - operation: pairwise-distance-calculation
    title: Pairwise distance calculation
    summary: Quantify differences where distance helps interpret a grouping.
    methods: [snp-distance-matrix]
    optional: true
  - operation: visualization
    title: Visualization
    summary: Show the distribution across groups if a figure helps.
    methods: [tree-trait-annotation]
    optional: true
    notes: >-
      Optional. Distinguish specimens that could not be typed from those typed
      as a different clade in any figure.
  - operation: interpretation
    title: Summarize by sample type and facility
    summary: Count specimens by species and clade within each group.
    methods: [stratified-count-summary]
    notes: >-
      Report eligible, analyzed, and successfully typed counts for every group.
      Interpret differences between groups in light of how many specimens each
      contributed and how many could be typed.
---
This protocol answers a descriptive question: what was found, in what kinds of specimen, and where. It is not a relatedness analysis. Typing places each specimen in a named group that other laboratories use, which is what makes the counts comparable, but specimens sharing a clade or sequence type are not thereby part of one transmission chain.

The organism decides the route through the middle of the protocol, which is why the sequence-generation and typing steps offer several methods: a viral clade scheme works from consensus genomes, bacterial and fungal schemes from assemblies, and phylogenetic placement from an alignment. The steps either side are the same in all cases, and the ones that matter most for the answer are the first and the last.

Those two steps are where this kind of analysis usually goes wrong. Counting what happened to be sequenced, rather than what was eligible, produces a distribution that reflects collection and sequencing practice. Treating specimens that could not be typed as negatives does the same. Every count here is reported with the denominator it came from, and unassigned results stay visible as their own category.

### Sequencing and analysis record

Record, alongside the counts: the sequencing assay, the quality review and which
specimens failed it, the species identification method and its database version,
the typing scheme and its version, the reference if one was used, and the
assembly or consensus approach. Scheme versions matter most here, because the
same genome can carry different clade labels under two versions of one scheme,
and a count without them cannot be compared against the next period's.
