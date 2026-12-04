---
title: Bacterial phylogenomic surveillance
summary: Determine how bacterial isolates are related to one another from whole-genome SNP phylogenies and pairwise SNP distances, for cluster detection and outbreak investigation.
organisms: [Bacteria]
inputs: [raw-reads, candidate-references, contextual-samples, epi-data, specimen-roster, typing-scheme]
input_notes:
  candidate-references: Required only for reference-based variant calling.
  contextual-samples: Required for relatedness analysis; isolates external to the investigation, against which the cases are compared.
  specimen-roster: Required for descriptive analysis; provides the denominator for the group summary, including specimens not sequenced.
  typing-scheme: Required only for scheme-based subtyping.
result: A whole-genome SNP phylogeny and pairwise SNP distance matrix describing isolate relatedness, with subtype assignments where made and, for descriptive analysis, specimen counts by sample type and collection facility.
steps:
  - operation: sample-selection
    methods: [epidemiologically-informed-sample-selection, criteria-based-specimen-selection]
    notes: >-
      The selection method should be determined by the objective of the
      analysis, as sample composition constrains the conclusions that can be
      drawn. Select the method accordingly and document the criteria applied.
  - operation: read-processing
    methods: [read-quality-assessment, contamination-screening, quality-and-adapter-trimming]
    notes: >-
      Assessment and trimming are performed in a single pass. Record isolates
      that fail assessment or show evidence of contamination, as contaminated
      read sets inflate pairwise distances and may misplace an isolate relative
      to its cluster.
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
      The species determines the typing scheme, the reference, the mask, and the
      distance expected between linked cases. Whole-genome identity resolves
      close relatives that read-based classification leaves ambiguous;
      read-based classification applies where no assembly is available or a
      mixed sample requires characterization. Record the route used for each
      call.
  - operation: subtyping
    summary: Assign subtypes prior to reference selection.
    methods: [distance-based-subtyping, scheme-based-subtyping]
    optional: true
    notes: >-
      Subtyping is required where the collection spans more than one lineage, as
      the groups formed determine the reference used for each. Distance-based
      grouping requires no scheme; scheme-based assignment yields labels
      comparable between laboratories and with historical records. The two may
      be combined. Omit only where the collection is known to constitute a
      single closely related group.
  - operation: reference-selection
    summary: Select a reference genome for each subtype; required for reference-based SNP calling.
    methods: [lineage-matched-reference-selection, distance-based-reference-screening]
    optional: true
    notes: >-
      References are selected per subtype rather than per collection, as mapping
      quality differs between groups. Site masking, reference-based SNP calling,
      and recombination filtering each require a reference; omit this step only
      where reference-free SNP calling is used.
  - operation: site-masking
    methods: [mobile-element-masking, repeat-and-paralog-masking, custom-masking]
    optional: true
    notes: Recommended for most bacterial references.
  - operation: genome-assembly-and-variant-calling
    title: Variant calling
    summary: Call SNPs against a reference or directly between samples.
    methods: [reference-based-snp-calling, reference-free-snp-calling]
    notes: >-
      Reference-based calling retains genome coordinates, which recombination
      filtering requires; reference-free calling requires no reference but
      retains only variable sites. Call variants within a subtype rather than
      across the collection, as a core defined by the most distant samples is
      correspondingly reduced.
  - operation: recombination-filtering
    summary: Mask recombinant regions; requires reference-based SNP calling.
    methods: [iterative-recombination-detection]
    optional: true
    notes: >-
      Recommended for most bacterial species; omission is appropriate only for
      largely clonal species.
  - operation: phylogenetic-inference
    methods: [maximum-likelihood-phylogeny]
  - operation: pairwise-distance-calculation
    methods: [snp-distance-matrix]
    notes: >-
      Calculate distances from the alignment used to infer the phylogeny, so
      that both results describe the same data. Distances derived from different
      references are not comparable.
  - operation: visualization
    summary: Display the phylogeny with sample metadata and subtype assignments.
    methods: [tree-trait-annotation]
    optional: true
    notes: >-
      Annotation with facility, unit, or collection period supports cluster
      interpretation. Samples with missing data are distinguished from those in
      which the trait was absent.
  - operation: summary-and-interpretation
    methods: [threshold-and-epi-interpretation, stratified-count-summary]
    optional: true
    notes: >-
      Select the products the analysis requires: threshold and epidemiological
      interpretation for relatedness, the group summary for descriptive
      analysis. Group summaries report eligible, analyzed, and successfully
      subtyped counts per group.

---

This protocol measures relatedness between bacterial isolates by whole-genome comparison. It is distinct from gene-targeted surveillance, such as the detection and tracking of antimicrobial resistance determinants. Recombination is frequent in bacteria, so the core SNP alignment is filtered for recombination before the final phylogeny is inferred.

The protocol serves two objectives along a single path, differing in sample selection and in the product taken from the final step: relatedness analysis takes the threshold and epidemiological interpretation, descriptive analysis the counts by sample type and collection facility. The required steps are otherwise identical.

Assembly and species identification precede subtyping, as the species determines the scheme from which a subtype is assigned. Subtyping precedes reference selection, as the groups formed determine the reference used for each. A reference maps well only across closely related samples: applied to a collection spanning several lineages, the shared core is reduced to the sequence common to the most distant samples, and the resulting distances understate the differences they are intended to measure. Distances from groups analyzed against different references are not comparable.

Both results depend on the proportion of each genome compared, so the core alignment size is reported with them. The phylogeny indicates which isolates group; the distance matrix indicates how closely. Neither establishes transmission, and the final step combines them with the epidemiological data.

The roster-based selection, subtyping, and group summary steps derive from a protocol outline contributed by Andrew Lang.

### Sequencing and analysis record

Record with the results: the sequencing assay; the read assessment outcome, including isolates excluded; the subtyping basis, being either the scheme and its version or the distance measure and threshold; the reference and assembly approach; the alignment and filtering parameters; and the phylogenetic and distance methods with their versions. Document any species-specific criteria applied in interpreting groups. Distances produced by different pipelines, or by one pipeline against different references, are not interchangeable.
